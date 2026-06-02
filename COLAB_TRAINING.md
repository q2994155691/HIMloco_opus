# Colab 訓練 HIMLoco

目標：在 Colab 網頁上訓練 `opus` task。  
前提：repo 已推到 GitHub，`IsaacGym_Preview_4_Package.tar.gz` 已放到 Google Drive。

建議 Drive 路徑：

```text
/content/drive/MyDrive/IsaacGym_Preview_4_Package.tar.gz
```

## 1. 開 Colab GPU

Colab 選：

```text
Runtime -> Change runtime type -> GPU
```

檢查 GPU：

```bash
!nvidia-smi
```

## 2. 掛載 Google Drive

```python
from google.colab import drive
drive.mount("/content/drive")
```

檢查 Isaac Gym 壓縮包：

```bash
!ls -lh /content/drive/MyDrive/IsaacGym_Preview_4_Package.tar.gz
```

## 3. 安裝 conda

```python
!pip install -q condacolab
import condacolab
condacolab.install()
```

這一步會重啟 Colab。重啟後繼續下一步。

## 4. 建 Python 3.8 環境

```bash
!conda create -n himloco python=3.8 -y
```

```bash
!conda run -n himloco pip install \
  torch==1.10.0+cu113 torchvision==0.11.1+cu113 torchaudio==0.10.0+cu113 \
  -f https://download.pytorch.org/whl/cu113/torch_stable.html
```

```bash
!conda run -n himloco pip install matplotlib==3.5.3 numpy==1.21.6 tensorboard==2.11.2 ninja
```

## 5. 安裝 Isaac Gym

```bash
!tar -xzf /content/drive/MyDrive/IsaacGym_Preview_4_Package.tar.gz -C /content
!conda run -n himloco pip install -e /content/isaacgym/python
```

檢查：

```bash
!conda run -n himloco python -c "import isaacgym; print('isaacgym ok')"
```

## 6. clone repo 並安裝

把 `YOUR_NAME` 換成你的 GitHub 帳號或組織名。

```bash
!git clone https://github.com/YOUR_NAME/HIMLoco.git /content/HIMLoco
!conda run -n himloco pip install -e /content/HIMLoco/rsl_rl
!conda run -n himloco pip install -e /content/HIMLoco/legged_gym
```

## 7. 把 log 存到 Drive

避免 Colab 斷線後 checkpoint 消失。

```bash
!mkdir -p /content/drive/MyDrive/himloco_logs
!rm -rf /content/HIMLoco/legged_gym/logs
!ln -s /content/drive/MyDrive/himloco_logs /content/HIMLoco/legged_gym/logs
```

## 8. 先跑小測試

```bash
!conda run --no-capture-output -n himloco bash -lc '\
cd /content/HIMLoco && \
export PYTHONPATH=/content/HIMLoco/legged_gym:/content/HIMLoco/rsl_rl:$PYTHONPATH && \
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH && \
python legged_gym/legged_gym/scripts/train.py \
  --task opus \
  --run_name colab_test \
  --num_envs 256 \
  --max_iterations 10'
```

如果這一步能跑完，就可以正式訓練。

## 9. 正式訓練

T4 建議先用 `512` 或 `1024`，不要一開始就用 `4096`。

```bash
!conda run --no-capture-output -n himloco bash -lc '\
cd /content/HIMLoco && \
export PYTHONPATH=/content/HIMLoco/legged_gym:/content/HIMLoco/rsl_rl:$PYTHONPATH && \
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH && \
python legged_gym/legged_gym/scripts/train.py \
  --task opus \
  --run_name colab_opus_20000 \
  --num_envs 1024 \
  --max_iterations 20000'
```

如果 CUDA out of memory，把 `--num_envs` 改小：

```text
1024 -> 512 -> 256
```

## 10. 斷線後續訓

重新完成前面的掛載、安裝、clone、log symlink 後，跑：

```bash
!conda run --no-capture-output -n himloco bash -lc '\
cd /content/HIMLoco && \
export PYTHONPATH=/content/HIMLoco/legged_gym:/content/HIMLoco/rsl_rl:$PYTHONPATH && \
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH && \
python legged_gym/legged_gym/scripts/train.py \
  --task opus \
  --resume \
  --load_run -1 \
  --checkpoint -1 \
  --run_name colab_opus_20000 \
  --num_envs 1024 \
  --max_iterations 20000'
```

## 11. TensorBoard

```python
%load_ext tensorboard
%tensorboard --logdir /content/drive/MyDrive/himloco_logs
```

## 最常見問題

- `import isaacgym` 失敗：確認 `/content/isaacgym/python` 存在，重新跑第 5 步。
- CUDA out of memory：降低 `--num_envs`。
- Colab 斷線：正常現象，用第 10 步續訓。


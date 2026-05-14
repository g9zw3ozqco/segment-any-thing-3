# Segment Anything Docker 使用说明

本说明基于官方仓库 `facebookresearch/segment-anything`，当前仓库内容对应的是 `SAM 1`。

仓库根目录已提供可直接运行的 CPU 版 Docker 镜像定义文件 `Dockerfile.cpu`，并已修复以下两个常见问题：

- 补充 `libgl1`，避免 `opencv-python` 启动时报 `libGL.so.1` 缺失
- 默认增加 `--device cpu`，避免 CPU 版 `torch` 错误使用 `cuda`

## 1. 构建镜像

在仓库根目录执行：

```powershell
docker build -f Dockerfile.cpu -t sam-cpu .
```

## 2. 运行默认示例

下面命令会：

- 使用镜像内置的 `sam_vit_b_01ec64.pth`
- 处理仓库自带图片 `assets/masks2.jpg`
- 将输出结果写到宿主机当前目录下的 `docker_output`

```powershell
if (!(Test-Path '.\docker_output')) { New-Item -ItemType Directory -Path '.\docker_output' | Out-Null }
docker run --rm -v "${PWD}\docker_output:/output" sam-cpu
```

成功后可在以下目录看到结果：

```text
docker_output\masks2\
```

其中包含：

- 多张二值 mask 图片，例如 `0.png`
- 结果索引文件 `metadata.csv`

## 3. 处理你自己的图片

如果要处理本机图片，例如 `E:\data\test.jpg`，推荐把目录挂载到容器中：

```powershell
if (!(Test-Path '.\my_output')) { New-Item -ItemType Directory -Path '.\my_output' | Out-Null }

docker run --rm `
  -v "E:\data:/input" `
  -v "${PWD}\my_output:/output" `
  sam-cpu `
  python scripts/amg.py `
  --checkpoint /models/sam_vit_b_01ec64.pth `
  --model-type vit_b `
  --device cpu `
  --input /input/test.jpg `
  --output /output
```

如果要一次处理整个文件夹，也可以把 `--input` 改成目录，例如 `/input/images`。

## 4. 可选参数

常用参数如下：

```powershell
python scripts/amg.py `
  --checkpoint /models/sam_vit_b_01ec64.pth `
  --model-type vit_b `
  --device cpu `
  --input /input/test.jpg `
  --output /output `
  --points-per-side 32 `
  --pred-iou-thresh 0.88 `
  --stability-score-thresh 0.95
```

说明：

- `--model-type` 可选 `vit_b`、`vit_l`、`vit_h`
- `--device cpu` 适用于当前 Docker CPU 方案
- `--convert-to-rle` 可输出 COCO RLE 格式 json

## 5. 已验证结果

在当前机器上已验证以下命令可以成功执行：

```powershell
docker build -f Dockerfile.cpu -t sam-cpu .
docker run --rm -v "${PWD}\docker_output:/output" sam-cpu
```

并成功生成：

```text
docker_output\masks2\metadata.csv
docker_output\masks2\0.png
```

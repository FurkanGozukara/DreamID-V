<!-- SECOURSES:START -->
<div align="center">

# DreamID-V: High-Fidelity Video Face Swap With a Diffusion Transformer

**Research code from Tsinghua University and ByteDance that swaps a face in a video with a diffusion transformer, in 480p and 720p, on top of the Wan 2.1 1.3B components.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=yysvBBZEskM"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the SECourses 1-click installers, files and updates from Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [bytedance/DreamID-V](https://github.com/bytedance/DreamID-V)

DreamID-V is a video face swapping model by researchers from Tsinghua University and ByteDance. It takes a video and a picture of a face and renders the clip with the new identity, in 480p or 720p.

Below are the face and head swap apps that we install and maintain.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=yysvBBZEskM"><img src="https://img.youtube.com/vi/yysvBBZEskM/maxresdefault.jpg" width="100%" alt="Which Henge Studio Fits Your Video? Motion Transfer, Character Swap or Head Swap"></a><br><a href="https://www.youtube.com/watch?v=yysvBBZEskM"><b>Which Henge Studio Fits Your Video? Motion Transfer, Character Swap or Head Swap</b></a><br><a href="https://furkangozukara.com/videos/my-husky-learned-to-dance-with-ai-motion-transfer-from-any-video-in/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=Bd5P7qz5wxU"><img src="https://img.youtube.com/vi/Bd5P7qz5wxU/maxresdefault.jpg" width="100%" alt="MiniMax H3 Now Edits Real Videos: Face Swap, New Backgrounds, Relight and Upscale"></a><br><a href="https://www.youtube.com/watch?v=Bd5P7qz5wxU"><b>MiniMax H3 Now Edits Real Videos: Face Swap, New Backgrounds, Relight and Upscale</b></a><br><a href="https://furkangozukara.com/videos/swap-the-face-background-and-lighting-of-your-own-video-with-ai/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [AI Face Swap App Tutorials: Photos, Videos and Real Time](https://furkangozukara.com/playlists/ai-face-swap-app-tutorials-photos-videos-and-real-time/): Install and use open source AI face swap apps on your PC or a cloud GPU: swap faces in photos and videos, run real-time face swap.
- [How to Install FaceFusion on Windows, RunPod and Massed Compute (1-Click)](https://furkangozukara.com/guides/facefusion-install-windows-cloud/): FaceFusion install on Windows, RunPod and Massed Compute with 1-click installers, plus requirements, CUDA and cuDNN checks, cloud setup and common error fixes.
- [Face Swap, Deepfake and Talking Avatar Apps](https://furkangozukara.com/topics/face-swap/): FaceFusion, VisoMaster, Rope, Roop Unleashed, Deep Live Cam, LivePortrait, FantasyTalking and other face and portrait apps with 1-click installers.

## 🧩 Related SECourses apps and posts

- **[VisoMaster Fusion 1-Click Installer: 0-Shot Face Swap & Deep Fake App](https://www.patreon.com/posts/121570322)**: VisoMaster Fusion is a state of the art face swap studio for images, video, webcam and VR180 footage, now with DeepFaceLab DFM model support and TensorRT. ([guide](https://furkangozukara.com/apps/visomaster-fusion-1-click-installer-0-shot-face-swap-deep-fake-app/))
- **[Henge 1-Click Video Studio: Character Swap, Motion Transfer, Head Swap](https://www.patreon.com/posts/174217342)**: Henge uses MiniMax H3 to swap characters, transfer motion, swap heads and sharpen videos; a 12 second Character Swap took about 4 minutes on an RTX 5090. ([guide](https://furkangozukara.com/apps/henge-1-click-video-studio-character-swap-motion-transfer-head-swap/))
- **[FaceFusion 3.5 1-Click Installers: DeepFake App for Windows & Cloud](https://www.patreon.com/posts/103765029)**: FaceFusion 3.5.2 deepfake and face swap app with 1-click installers that now use uv, so installs run up to 100x faster on RunPod and faster on Windows. ([guide](https://furkangozukara.com/apps/facefusion-3-5-1-click-installers-deepfake-app-for-windows-cloud/))

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# DreamID-V: Bridging the Image-to-Video Gap for High-Fidelity Face Swapping via Diffusion Transformer

<p align="center">
  <a href="https://guoxu1233.github.io/DreamID-V/">🌐 Project Page</a> |
  <a href="https://arxiv.org/abs/2601.01425">📜 Arxiv</a> |
  <a href="https://huggingface.co/XuGuo699/DreamID-V">🤗 Models</a> |
</p>

> **DreamID-V: Bridging the Image-to-Video Gap for High-Fidelity Face Swapping via Diffusion Transformer**<br>
> [Xu Guo](https://github.com/Guoxu1233/)<sup> * </sup>, [Fulong Ye](https://scholar.google.com/citations?user=-BbQ5VgAAAAJ&hl=zh-CN/)<sup> * </sup>, [Xinghui Li](https://crayon-shinchan.github.io/xinghui99.github.io/)<sup> *</sup>, [Pengqi Tu](https://openreview.net/profile?id=%7EPengqi_Tu1), [Pengze Zhang](https://pangzecheung.github.io/Homepage/), [Qichao Sun](https://github.com/sun631998316), [Songtao Zhao](https://openreview.net/profile?id=~Songtao_Zhao1)<sup> &dagger;</sup>, [Xiangwang Hou](https://scholar.google.com/citations?user=bpskf9kAAAAJ&hl=zh-CN)<sup> &dagger;</sup> [Qian He](https://scholar.google.com/citations?user=9rWWCgUAAAAJ)
> <br><sup> * </sup>Equal contribution,<sup> &dagger; </sup>Corresponding author
> <br>Tsinghua University | Intelligent Creation Team, ByteDance<br>

<p align="center">
<img src="assets/teaser.png" width=95%>
<p>

## 🔥 News
- [01/06/2026] 🔥 Our [paper](https://arxiv.org/abs/2601.01425) is released! 
- [01/05/2026] 🔥 Our code is released!
- [12/17/2025] 🔥 Our [project](https://guoxu1233.github.io/DreamID-V/) is released!
- [08/11/2025] 🎉 Our image version [DreamID](https://superhero-7.github.io/DreamID/) is accepted by SIGGRAPH Asia 2025!


## ⚡️ Quickstart

### Model Preparation
| Models       | Download Link                                                                                                                                           |    Notes                      |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| DreamID-V | 🤗 [Huggingface](https://huggingface.co/XuGuo699/DreamID-V)   | Supports 480P & 720P 
| Wan-2.1 | 🤗 [Huggingface](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B) | VAE & Text encoder

### Installation


Install dependencies:
```sh
# Ensure torch >= 2.4.0
pip install -r requirements.txt
```


#### DreamID-V-Wan-1.3B

- Single-GPU inference

``` sh
python generate_dreamidv.py \
    --size 832*480 \
    --ckpt_dir wan2.1-1.3B path \
    --dreamidv_ckpt dreamidv.pth path  \
    --sample_steps 50 \
    --base_seed 42
```

- Multi-GPU inference using FSDP + xDiT USP

``` sh
pip install "xfuser>=0.4.1"
torchrun --nproc_per_node=2 generate_dreamidv.py \
    --size 832*480 \
    --ckpt_dir wan2.1-1.3B path \
    --dreamidv_ckpt dreamidv.pth path  \
    --sample_steps 50 \
    --dit_fsdp \
    --t5_fsdp \
    --ulysses_size 2 \
    --ring_size 1 \
    --base_seed 42
```

## 👍 Acknowledgements
Our work builds upon and is greatly inspired by several outstanding open-source projects, including [Wan2.1](https://github.com/Wan-Video/Wan2.1), [Phantom](https://github.com/Phantom-video/Phantom), [OpenHumanVid](https://github.com/fudan-generative-vision/OpenHumanVid), [Follow-Your-Emoji](https://github.com/mayuelala/FollowYourEmoji). We sincerely thank the authors and contributors of these projects for generously sharing their excellent codes and ideas.


## 📧 Contact
If you have any comments or questions regarding this open-source project, please open a new issue or contact [Xu Guo](https://github.com/Guoxu1233/) and [Fulong Ye](https://github.com/superhero-7).

## ⭐ Citation

If you find our work helpful, please consider citing our paper and leaving valuable stars

```
@misc{guo2026dreamidvbridgingimagetovideogaphighfidelity,
      title={DreamID-V:Bridging the Image-to-Video Gap for High-Fidelity Face Swapping via Diffusion Transformer}, 
      author={Xu Guo and Fulong Ye and Xinghui Li and Pengqi Tu and Pengze Zhang and Qichao Sun and Songtao Zhao and Xiangwang Hou and Qian He},
      year={2026},
      eprint={2601.01425},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2601.01425}, 
}
```

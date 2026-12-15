<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img
    alt="Ayen (@ayenayen) — AI/ML Engineer, Data Engineering &amp; Full-Stack Builder based in Bandung"
    src="./assets/banner-dark.svg"
    width="100%"
  />
</picture>

<p align="center">
  <a href="https://pathfind.id"><img src="https://img.shields.io/badge/Pathfind-pathfind.id-6366F1?style=flat-square&logo=vercel&logoColor=white" alt="Pathfind Live Product" /></a>
  <a href="https://github.com/ayenayen?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-1E293B?style=flat-square&logo=github&logoColor=22D3EE" alt="GitHub Repositories" /></a>
</p>

### `whoami`

Hi, I'm **Ayen** — an engineer based in **Bandung** building practical systems at the intersection of **Computer Vision**, **NLP/Speech AI**, **Dimensional Data Warehousing**, and **AI-powered web products** ([pathfind.id](https://pathfind.id)).

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class Ayen:
    handle: str = "@ayenayen"
    location: str = "Bandung, Indonesia"
    focus: tuple[str, ...] = (
        "Computer Vision",
        "NLP & Speech AI",
        "Kimball Data Warehousing & BI",
        "AI Web Products",
    )
    shipping: str = "https://pathfind.id"
    stack: dict[str, list[str]] = field(default_factory=lambda: {
        "ai_ml": ["PyTorch", "TorchAudio", "Transformers", "OpenCV", "MediaPipe", "Scikit-learn"],
        "data":  ["Python", "Pandas", "SQLAlchemy", "MySQL", "Power BI"],
        "web":   ["TypeScript", "Next.js", "React", "Redux Toolkit", "Streamlit"],
    })
```

---

### `ls ./featured-projects`

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/ayenayen/academic-scheduling-dwh">academic-scheduling-dwh</a></strong> <code>DATA ENG</code>
      <br /><br />
      End-to-end Kimball Star/Galaxy Schema Data Warehouse &amp; BI pipeline for academic scheduling and teaching operations.
      <br /><br />
      <code>Python</code> <code>Pandas</code> <code>SQLAlchemy</code> <code>MySQL 8.0</code> <code>Power BI</code>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/ayenayen/pytorch-cifar10-cnn">pytorch-cifar10-cnn</a></strong> <code>VISION</code>
      <br /><br />
      Deep Learning &amp; Computer Vision portfolio featuring PyTorch CNN classification on CIFAR-10 and YOLOv4 object detection.
      <br /><br />
      <code>PyTorch</code> <code>OpenCV</code> <code>TensorFlow</code> <code>Scikit-learn</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/ayenayen/pathfind-resume">pathfind-resume</a></strong> <code>PRODUCT</code>
      <br /><br />
      Free ATS-friendly resume builder and PDF parser powering <a href="https://pathfind.id">pathfind.id</a>.
      <br /><br />
      <code>TypeScript</code> <code>Next.js</code> <code>React</code> <code>Redux Toolkit</code> <code>React-PDF</code>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/ayenayen/humic-voiceguard">humic-voiceguard</a></strong> <code>SPEECH AI</code>
      <br /><br />
      Speech and audio processing pipeline with Hugging Face Transformers inference, JiWER evaluation, and interactive visualization.
      <br /><br />
      <code>PyTorch</code> <code>TorchAudio</code> <code>Transformers</code> <code>Librosa</code> <code>Streamlit</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/ayenayen/Accesibility-app">Accesibility-app</a></strong> <code>REAL-TIME CV</code>
      <br /><br />
      Real-time Sign Language Translator built with hand-landmark tracking and machine learning for accessibility support.
      <br /><br />
      <code>Python</code> <code>MediaPipe</code> <code>OpenCV</code> <code>Scikit-learn</code>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/ayenayen/Pathfinder-AI-Web">Pathfinder-AI-Web</a></strong> <code>GEN-AI</code>
      <br /><br />
      AI-assisted career navigation web application integrated with Google Gemini API (<a href="https://pathfind.id">pathfind.id</a>).
      <br /><br />
      <code>Python</code> <code>Streamlit</code> <code>Google Gemini API</code>
    </td>
  </tr>
</table>

---

### `cat ./tech-stack`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,pytorch,tensorflow,opencv,sklearn,mysql,ts,nextjs,react,redux,tailwind,git&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py,pytorch,tensorflow,opencv,sklearn,mysql,ts,nextjs,react,redux,tailwind,git&theme=light" />
    <img
      src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,opencv,sklearn,mysql,ts,nextjs,react,redux,tailwind,git&theme=dark"
      alt="Tech stack: Python, PyTorch, TensorFlow, OpenCV, Scikit-learn, MySQL, TypeScript, Next.js, React, Redux, Tailwind CSS, Git"
    />
  </picture>
</p>

<p align="center">
  <code>$ echo "Turning data-driven models into real-world impact."</code>
</p>

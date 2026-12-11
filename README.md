<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&duration=2500&pause=600&color=00FF88&center=true&vCenter=true&width=700&lines=%24+whoami+%E2%86%92+Full+Stack+Dev+%7C+Alfenas+MG+%F0%9F%87%A7%F0%9F%87%B7;%24+cat+stack.txt+%E2%86%92+C%23+%2F+.NET+%2F+React+%2F+PostgreSQL;%24+./learnly+--status+%E2%86%92+building+something+real+%F0%9F%9A%80;%24+ls+skills%2F+%E2%86%92+clean-arch+jwt+efcore+groq-api+tanstack)](https://git.io/typing-svg)

</div>

<br/>

<div align="center">

![](https://img.shields.io/badge/CS_%40_Unifal-2026-00FF88?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/Bootcamp-Itera360_%7C_580h-00CFFF?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/Role-Dev_%26_Monitor-FF6E96?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/Location-Alfenas%2C_MG-FFD700?style=flat-square&labelColor=0d1117)

</div>

<br/>

---

## 👾 &nbsp;`~/whoami`

```bash
$ cat about.txt
```

> **19 anos**, 2º período de **Ciência da Computação** na **Unifal** (Alfenas/MG)  
> Full Stack: **C# · .NET · React · PostgreSQL**, com a IA da **Groq** no backend  
> **Monitor de programação** e **Desenvolvedor Fullstack**  
> Construindo a **Learnly**, minha EdTech de preparação pro ENEM 🎓  
> Interesses: **IA aplicada, segurança e arquitetura**

> `código limpo > código esperto` &nbsp;·&nbsp; `segurança não é opcional` &nbsp;·&nbsp; `produto > stack`

<br/>

---

## 🚀 &nbsp;`~/learnly` — flagship product

<table>
<tr>
<td>

```bash
$ cat learnly/README.md
```

**Learnly** é uma plataforma de preparação para o ENEM  
com simulados adaptativos e feedback por questão via IA.

Começou como projeto pessoal.  
Depois de uma apresentação pública →  
**oferta real de deploy em escola.** 🎓

```bash
$ curl -s learnly/status
> stage:   pre-production
> users:   growing
> infra:   load test em andamento (k6)
> ai:      Groq — llama-3.1-8b-instant
```

</td>
<td>

```json
// learnly/stack.json
{
  "backend": [
    "C#  · .NET 8",
    "Clean Architecture",
    "Entity Framework Core",
    "JWT + HttpOnly Cookies"
  ],
  "frontend": [
    "React",
    "TanStack Query",
    "CSS Modules"
  ],
  "database": "PostgreSQL / Neon",
  "ai":       "Groq API (batch inference)"
}
```

</td>
</tr>
</table>

```diff
+ [✓] IDOR prevention     — userId via JWT claims, nunca da rota
+ [✓] AI feedback         — batch único por simulado, por questão
+ [✓] Cache inteligente   — staleTime: Infinity + invalidateQueries cross-page
+ [✓] Segurança           — sem ex.Message exposto, sem magic strings
+ [✓] Produto real        — pitch page, market sizing, pricing tiers
+ [✓] Prova social        — oferta de deploy em escola após demo
```

<div align="center">

[![](https://img.shields.io/badge/Learnly.API-C%23%20%7C%20.NET%20%7C%20Clean%20Arch-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://github.com/joao-hollanda/Learnly.API)
&nbsp;
[![](https://img.shields.io/badge/Learnly.APP-React%20%7C%20JavaScript-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://github.com/joao-hollanda/Learnly.APP)

</div>

<br/>

---

## 📌 &nbsp;`~/now`

```bash
$ tail -f focus.log
```

- 🎓 &nbsp;**Learnly** em pré-produção — load test com **k6** e piloto de deploy em escola
- 🌐 &nbsp;**[hollanda.dev](https://www.hollanda.dev)** — landing page interativa
- 🤖 &nbsp;**tool calling** no chatbot MentorIA + experimentos de inferência local com **Ollama**
- 📚 &nbsp;1º período de CC — álgebra linear, C++ e Linux/Shell na veia

<br/>

---

## 🛠 &nbsp;`~/stack`

<div align="center">

| Layer | Tech |
|:---:|:---|
| ![](https://img.shields.io/badge/BACKEND-0d1117?style=for-the-badge) | ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Clean Arch](https://img.shields.io/badge/Clean_Architecture-6c63ff?style=flat-square) ![REST](https://img.shields.io/badge/REST_API-ff6e96?style=flat-square) |
| ![](https://img.shields.io/badge/FRONTEND-0d1117?style=for-the-badge) | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TanStack](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) ![CSS Modules](https://img.shields.io/badge/CSS_Modules-1572B6?style=flat-square&logo=css3&logoColor=white) |
| ![](https://img.shields.io/badge/DATABASE-0d1117?style=for-the-badge) | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![Neon](https://img.shields.io/badge/Neon-00E699?style=flat-square&logo=neon&logoColor=black) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) |
| ![](https://img.shields.io/badge/AUTH_/_AI-0d1117?style=for-the-badge) | ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![Groq](https://img.shields.io/badge/Groq_API-F55036?style=flat-square) |
| ![](https://img.shields.io/badge/TOOLING-0d1117?style=for-the-badge) | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Scrum](https://img.shields.io/badge/Scrum-009FDA?style=flat-square&logo=scrumalliance&logoColor=white) |

</div>

<br/>

---

## 📊 &nbsp;`~/stats`

<div align="center">

[![](https://github-readme-stats.vercel.app/api?username=joao-hollanda&show_icons=true&hide_border=true&bg_color=0d1117&title_color=00FF88&icon_color=00CFFF&text_color=8b949e&ring_color=00FF88&include_all_commits=true&count_private=true)](https://github.com/joao-hollanda)
[![](https://github-readme-stats.vercel.app/api/top-langs/?username=joao-hollanda&layout=compact&langs_count=5&hide_border=true&bg_color=0d1117&title_color=00FF88&text_color=8b949e)](https://github.com/joao-hollanda)

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=joao-hollanda&hide_border=true&background=0d1117&ring=00FF88&fire=FF6E96&currStreakLabel=00FF88&sideLabels=8b949e&dates=8b949e&currStreakNum=ffffff&sideNums=ffffff)](https://git.io/streak-stats)

</div>

<div align="center">

[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=joao-hollanda&bg_color=0d1117&color=00FF88&line=00CFFF&point=FF6E96&area=true&hide_border=true)](https://github.com/joao-hollanda)

</div>

<br/>

---

## 📡 &nbsp;`~/contact`

<div align="center">

[![Portfolio](https://img.shields.io/badge/hollanda.dev-00FF88?style=for-the-badge&logo=vercel&logoColor=black)](https://www.hollanda.dev)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/joao-victor-hollanda)
&nbsp;
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/joao-hollanda)

<br/>

![](https://komarev.com/ghpvc/?username=joao-hollanda&style=flat-square&color=00FF88&label=profile+views)

</div>

<br/>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00FF88,50:00CFFF,100:FF6E96&height=80&section=footer"/>
</div>

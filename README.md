# Français — Notes de cours

Ce dépôt rassemble les notes de cours de français d'**Osvaldo L. Santos-Pereira**, rédigées en **LaTeX (LuaLaTeX)** et accompagnées de documents PDF, d'illustrations et de ressources pédagogiques. Il s'agit d'un parcours progressif d'apprentissage du français, du niveau A1 vers des niveaux plus avancés, avec le **portugais comme langue d'explication**.

## Organisation des séances

Chaque séance donne lieu à **un seul document PDF** réunissant les contenus étudiés pendant cette séance. Les fichiers sources LaTeX et les images sont conservés afin de permettre la reproduction et la révision des documents.

| Séance | Sujet | Contenu |
| --- | --- | --- |
| [Leçon 01](Le%C3%A7on_01/) | *Se présenter et parler du quotidien* | Dialogue, vocabulaire, grammaire, conjugaison, prononciation, exercices et biographie de Blaise Pascal. |

## Méthode pédagogique

Les leçons privilégient les dialogues contextualisés entre **Oz** et **Dorothy**, la compréhension des structures grammaticales, la répétition orale et l'enrichissement progressif du vocabulaire. Les répliques et les exemples sont accompagnés d'explications et de traductions en portugais.

Chaque séance peut comprendre une couverture avec un résumé bilingue, des sections commençant sur de nouvelles pages, des tableaux de conjugaison, une transcription phonétique, des exercices et une courte biographie d'une personnalité francophone. Les séries illustrées de vocabulaire sont réparties par thèmes, notamment les objets, les lieux, les couleurs et l'alimentation, avec neuf mots par groupe.

## Guide de rédaction des leçons

La [Leçon 01](Le%C3%A7on_01/lesson01.pdf) constitue le modèle pédagogique et typographique du cours. Les [instructions pour les agents](AGENTS.md) et le [guide de génération des leçons](SKILL.md) définissent la méthode de rédaction, d’illustration, de composition et de vérification à suivre pour les séances suivantes.

## Compilation

Les documents sont composés avec **LuaLaTeX**, au format **A5**. À partir du répertoire d'une leçon, la compilation du fichier principal s'effectue normalement avec :

```bash
lualatex lesson01.tex
lualatex lesson01.tex
```

Les images utilisées par le document doivent être conservées dans le sous-répertoire `images/`. Chaque leçon suit la numérotation `lessonNN.tex` et `lessonNN.pdf`, dans le répertoire `Leçon_NN/`.

## À propos de l’auteur

**Dr Osvaldo L. Santos-Pereira**

<a href="mailto:olsp@if.ufrj.br">✉</a> **Courriel :** [olsp@if.ufrj.br](mailto:olsp@if.ufrj.br)  
<a href="https://ozsp12.github.io/">🌐</a> **Site académique :** [https://ozsp12.github.io/](https://ozsp12.github.io/)  
<a href="http://lattes.cnpq.br/6730251976463283">🎓</a> **CV Lattes :** [http://lattes.cnpq.br/6730251976463283](http://lattes.cnpq.br/6730251976463283)  
<a href="https://orcid.org/0000-0003-2231-517X"><img src="https://cdn.simpleicons.org/orcid/A6CE39" height="22" alt="ORCID" align="absmiddle"></a> **ORCID:** [https://orcid.org/0000-0003-2231-517X](https://orcid.org/0000-0003-2231-517X)  
<a href="https://scholar.google.com/citations?user=HIZp0X8AAAAJ&amp;hl=en"><img src="https://cdn.simpleicons.org/googlescholar/4285F4" height="22" alt="Google Scholar" align="absmiddle"></a> **Google Scholar:** [https://scholar.google.com/citations?user=HIZp0X8AAAAJ&hl=en](https://scholar.google.com/citations?user=HIZp0X8AAAAJ&hl=en)  
<a href="https://www.researchgate.net/profile/Osvaldo-Santos-Pereira"><img src="https://cdn.simpleicons.org/researchgate/00CCBB" height="22" alt="ResearchGate" align="absmiddle"></a> **ResearchGate:** [https://www.researchgate.net/profile/Osvaldo-Santos-Pereira](https://www.researchgate.net/profile/Osvaldo-Santos-Pereira)  
<a href="https://github.com/ozsp12"><img src="https://cdn.simpleicons.org/github/888888" height="22" alt="GitHub" align="absmiddle"></a> **GitHub:** [https://github.com/ozsp12](https://github.com/ozsp12)  
<a href="https://br.linkedin.com/in/ozsp12">in</a> **LinkedIn:** [https://br.linkedin.com/in/ozsp12](https://br.linkedin.com/in/ozsp12)  
<a href="https://substack.com/@olsp1982"><img src="https://cdn.simpleicons.org/substack/FF6719" height="22" alt="Substack" align="absmiddle"></a> **Substack:** [https://substack.com/@olsp1982](https://substack.com/@olsp1982)  
<a href="https://medium.com/@ozsp12"><img src="https://cdn.simpleicons.org/medium/888888" height="22" alt="Medium" align="absmiddle"></a> **Medium:** [https://medium.com/@ozsp12](https://medium.com/@ozsp12)  
<a href="https://www.youtube.com/@ozlsp12"><img src="https://cdn.simpleicons.org/youtube/FF0000" height="22" alt="YouTube" align="absmiddle"></a> **YouTube (Éducation) :** [https://www.youtube.com/@ozlsp12](https://www.youtube.com/@ozlsp12)  
<a href="https://www.youtube.com/@olsp1982"><img src="https://cdn.simpleicons.org/youtube/FF0000" height="22" alt="YouTube" align="absmiddle"></a> **YouTube (Recherche) :** [https://www.youtube.com/@olsp1982](https://www.youtube.com/@olsp1982)  
<a href="https://x.com/ozsp12"><img src="https://cdn.simpleicons.org/x/888888" height="22" alt="X" align="absmiddle"></a> **X:** [https://x.com/ozsp12](https://x.com/ozsp12)

## Remarque

Les notes sont des supports d'étude personnels et peuvent faire l'objet de corrections ou d'enrichissements. Les illustrations historiques reconstituées sont signalées comme telles.

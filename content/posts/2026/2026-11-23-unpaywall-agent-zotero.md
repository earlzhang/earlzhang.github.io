+++
date = '2026-11-23T10:43:59+08:00'
draft = false
title = 'Unpaywall：让 Agent 帮我自动下载论文'
description = "我一直手动找论文 PDF 再喂给 Agent 入库 Zotero，直到发现 Unpaywall 能按 DOI 调 API。配上「提及论文必附 DOI」的规则，检索入库整个流程 Agent 都能自己做了。"
tags = ["文献管理", "Zotero", "智能体", "论文检索"]
+++

因为写《给少数人的基金书》的缘故，一直在用Zotero 来整理文献，并用 Agent 辅助这个工作。

不过，或许是性格或者工作惯性，我还是习惯了很多年前积累下来的用 Google Scholar 或者 SSRN 搜索论文，然后自行找到 PDF 版本，下载后再喂给 Agent 导入 Zotero 的习惯。

今天知道了Unpaywall，才发现我这是绕了弯路。

Unpaywall是什么？下面是 AI 帮我整理的概要。

>**Unpaywall** 是一个由非营利组织 **OurResearch**（前身为 Impactstory）运营的开源学术数据库与索引服务，专门用于查找学术论文的**合法免费版本（开放获取，Open Access）**。截至目前，它已经从全球超过 50,000 家出版商、高校机构知识库和开源平台中索引了超过 5,750 万篇免费学术论文。 

<img src="https://earlmind.oss-cn-shanghai.aliyuncs.com/blog/20261123_104400_397_fa673a78_image-20261123104320068.png?x-oss-process=image/resize,w_1200/format,webp/quality,q_80" alt="image-20261123104320068" style="width:33%" />

虽然Google Scholar 或者 SSRN上也索引了大量免费 PDF，但是这两个东西，对 AI 都不友好，尤其是 SSRN，搭建在 Cloudflare 上，那个真人查验，让 Agent 可就麻烦多了。

Unpaywall不同，支持 API 接口，可以通过`https://api.unpaywall.org/v2/){DOI}?email=你的邮箱`的命令，直接获取论文的链接信息，免费额度每天 10 万次。

<img src="https://earlmind.oss-cn-shanghai.aliyuncs.com/blog/20261123_104400_657_eb942caa_tmp1jcdjgs9.png?x-oss-process=image/resize,w_1200/format,webp/quality,q_80" alt="image-20261123104235164" style="width:50%" />

当然，Unpaywall目前的接口，只支持 DOI 索引号。

这对我，倒不是难事。我在我的 Gemini 中，配置了一条自定义规则：

>当谈及经济学和投资领域的英文人名或者专有名词时，请始终采用 中文(英文) 的形式。当提及学术论文时，请采用类似“Investing in Interesting Times(在有趣的时代投资)”的格式，并请同步给出DOI信息。

这条规则，主要是让所有提及论文人名的时候，有统一的格式，方便我复制使用，而追加的 DOI 信息，遇上Unpaywall，就更方便了，直接把 DOI 信息扔给 Agent，它自动搜寻自动入库 Zotero。实在遇到公开网络没有的论文，再轮到我去用上图的权限人工下载。

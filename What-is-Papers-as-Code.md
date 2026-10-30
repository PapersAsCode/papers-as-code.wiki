# Papers as Code
Papers as Code (PaC) is based on the notion of Infrastructure as Code (IaC). PaC refers to this library but also the underlying idea.

In IaC, all the components of a company's infrastructure are artifacts—versionable, reusable, sharable, composable. The same idea can be reused for scientific papers, with similar benefits:

1. Paper code becomes easily distributable, composable, reusable
2. With tool ecosystems (such as Terraform for IaC) it becomes possible to, largely speaking, standardise 
3. With protocols surrounding PaC it becomes possible to , and share the parts of any paper that conforms to the standards

PaC requires a mental shift in what a paper is. We take, as a starting point, that all papers are built around a pipelines—you start with some data from various sources, you extract the data, preprocess it, pass it through programmatic or ML models, and finally transform it down to tables and graphs. You could say every paper "has a pipeline". Finally, a pipeline is composed of individual transforms—typed functions, taking data of one type to data of another.

You can say that every paper "has code", in the sense that to implement a paper, you have to write a significant amount of paper-specific code. This includes bespoke or fine-tuned ML models, programmatic models, data transformations, data extraction methods and so on. Oftentimes this code is not easily sharable, as papers are not published as libraries; you don't `import` papers into your code, rather you add a git submodule, or copy code directly.

Nothing here is particularly complex; PaC simply standardizes these things so every paper speaks the same language.

PaC's plan is to be as open as possible. The PaC engine will depend on an open specification. While the PaC library is Python, PaC tries to be as language agnostic as possible—by defining pipeline "islands", the engine can run components defined in varying languages, and data simply traverses a "wire format" across islands. Within an island, the language-specific PaC ecosystem can be used (e.g., importing Python-defined transforms). A Python island can import any Python paper, a Java island any Java paper.

**Possible** benefits of the PaC library and standards—many of which planned over the next year—include the following:
- Importable papers. Papers as Python code, so to speak.
- Opt-in for automated testing and deployment infrastructure.
- Built-in pipeline caching.
- Granular publishing (a paper, a transform), since everything is a pipeline.
- Cross-language support.
- Manuscript linking of pipeline outputs to LaTeX.
- Support for parameter sweeps.
- A powerful registry, allowing for complex searches based on PaC metadata (e.g., every paper built on this paper, or every model that accepts `Uterrances`, every source producing `Audio16K`)
- Sharable, reusable components across papers—transforms, data extraction, ML models.
- Granular authorship at the level of subpipelines/individual transforms.
- Streamlined meta-analyses at scale.
- Streamlined collaboration across labs.
- Fast and simple reviewer verification.
- Clean research code.
- Automated citation.
- Teaching: classic papers become easily runnable, understandable artifacts.
- Painless dependency conflicts. You can easily execute pipelines that require splitting your environments up e.g., unresolvable package collisions, transforms/papers intricately tied to old package versions etc., as any subpipeline can use a different environment.
- Everything is an artifact and can be referred by version and artifact id.
- Tooling around the library and standard—GUI paper manager and runner, online registry (downstream from PyPI) etc.

# Roadmap
- Work on the PaC library, metadata standard and paper engine.
- Implement a number of classic papers with it.
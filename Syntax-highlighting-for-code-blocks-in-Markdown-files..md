This package does not provide syntax highlighting for Prisma code blocks in Markdown files. Once you have the `PrismaHighlight` package installed (which is important because it provides the scope needed by the syntax), follow the given steps:

1. Copy the following syntax code and save it in a file called `Markdown (Prisma).sublime-syntax` in the `User` directory. The `User` directory can be navigated to by using `Preferences -> Browse Packages ...` from the main menu. The name of the syntax can theoretically be anything, but it's named as `Markdown (Prisma)` just because it extends the default `Markdown` syntax with added support for `Prisma`.

```yaml
%YAML 1.2
---
file_extensions:
  - md
scope: text.html.md
name: Markdown (Prisma)

extends: Packages/Markdown/Markdown.sublime-syntax

contexts:
  fenced-syntaxes:
    - meta_prepend: true
    - include: fenced-prisma

  fenced-prisma:
    - match: |-
         (?x)
          {{fenced_code_block_start}}
          ((?i:prisma))
          {{fenced_code_block_trailing_infostring_characters}}
      captures:
        0: meta.code-fence.definition.begin.prisma.markdown-gfm
        2: punctuation.definition.raw.code-fence.begin.markdown
        5: constant.other.language-name.markdown
      embed: scope:source.prisma
      embed_scope: markup.raw.code-fence.prisma.markdown-gfm
      escape: '{{code_fence_escape}}'
      escape_captures:
        0: meta.code-fence.definition.end.prisma.markdown-gfm
        1: punctuation.definition.raw.code-fence.end.markdown
```

2. Have a markdown file open & Use `View -> Syntax -> Open all with current extension as ...` & select `Markdown (Prisma)`

![Screenshot 2022-03-14 120333-depositphotos-bgremover](https://user-images.githubusercontent.com/34304644/158123948-3be26177-cd85-41cd-b17f-7ce97db5b00a.png)


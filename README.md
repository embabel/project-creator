# Embabel Agent Project Creator

Project creation wizard to create Java or Kotlin projects using the [Embabel agent framework](https://github.com/embabel/embabel-agent).

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white)

To run:

```bash
uvx --from git+https://github.com/embabel/project-creator.git project-creator

```

Optional arguments. If not provided, the wizard will prompt for them:

- `--repo` Template repository URL or selection number (1=Kotlin, 2=Java)
- `--project-name` Name of the project to create
- `--package` Package name (e.g. `com.example.myproject`)




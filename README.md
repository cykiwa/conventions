# F
## File
### Naming

- lowercase
- hyphens-instead-of-spaces

# G
## Git
### Commit Structures
#### Single-Line

```
git commit -m "<type>(<scope>): <summary>"
```
```
<type>(<optional scope>): <summary, 50 characters max>
```

#### Multi-Line

```
git commit -m "<type>(<scope>): <summary>" -m "<body>" -m "<footer>"
```
```
<type>(<optional scope>): <summary, 50 characters max>
<BLANK LINE>
<optional body, commit changes and reasons>
<BLANK LINE>
<optional footer, commit references: issues, contributers, etc.>
```

### Commit Types
#### Initial

```
git commit --allow-empty -m "init"
```

#### Codebase
Type|Example|Purpose
:---:|:---:|:---:
`feat`|feat: add user login|new features
`fix`|fix: patch login bug|bug fixes
`perf`|perf: optimize database query|performance improvements
`refactor`|refactor: simplify auth helper|code restructuring

#### Maintenance

Type|Example|Purpose
:---:|:---:|:---:
`chore`|chore: init .gitignore|routine tasks
`docs`|docs: update README|documentation
`style`|style: fix indentation|code formatting
`test`|test: add login unit tests|code testing

#### Tooling

Type|Example|Purpose
:---:|:---:|:---:
`build`|build: upgrade Tool from v1 to v2|build tools or external dependencies

# P
## Programming

# W
## Web
### Directory Structures
#### Static Site
##### Root Only

```
/
├─ assets/
├─ css/
├─ js/
└─ index.html
```

##### Subdomains

```
/
├─ sites/
│  ├─ www/
│  │  └─ index.html
│  └─ blog/
│     └─ index.html
└─ shared/
   ├─ assets/
   ├─ css/
   └─ js/
```

#### Web App
##### Root Only

```
/
├─ public/
├─ src/
│  ├─ pages/
│  └─ app.js
└─ package.json
```

##### Subdomains

```
/
├─ apps/
│  ├─ www/
│  │  ├─ public/
│  │  └─ src/
│  │     ├─ pages/
│  │     └─ app.js
│  └─ blog/
│     ├─ public/
│     └─ src/
│        ├─ pages/
│        └─ app.js
├─ packages/
│  └─ ui/
└─ package.json
```
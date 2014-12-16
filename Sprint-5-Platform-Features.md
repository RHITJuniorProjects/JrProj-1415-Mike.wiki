This Sprint encompasses several "loose-end" tasks for Platform team that do not fit well into specific use cases for the end user. All of the features are described here.

### Metrics Server (Under Development)
Tracking down various bugs that cause sporadic failures and data mishaps. [Trello Card](https://trello.com/c/pOLRQKbk/177-5-debug-metric-server)


### Database Security and Authentication (Completed, still providing support, may require enhancement)
Authentication and stricter rules are added to prevent data abnormalities. [Trello Card](https://trello.com/c/Gq7zcSCD/184-5-enhance-rules-to-severely-restrict-writing)

### Database Cleansing (Completed)
The data from Fall Term is to be replaced by clean data. This, combined with the stricter rules, should prevent future data abnormalities. [Trello Card](https://trello.com/c/0ssIypVY/185-3-clean-the-firebases)

### Windows Support (Completed, Providing Support)
The Henry command line interface (initializer and git hook) now supports GitBash and Cygwin on Windows. [Trello Card](https://trello.com/c/fPGQaPGC/179-1-make-henry-compatible-with-windows-gitbash) [Trello Card](https://trello.com/c/kLWml3Su/188-2-make-henry-compatible-with-windows-cygwin)

### Installer Research and Prototyping (Completed)
Debian and Homebrew packaging as well as Windows .EXE format are researched as possibilities to install the Henry CLI. A prototype of at least one of these three packaging systems is created as a proof of concept. [Trello Card](https://trello.com/c/KPQaHWwz/183-6-prototype-installers-for-henry-cli) [Trello Card](https://trello.com/c/ReHfdJwu/181-3-research-installers-for-henry-cli)

### Svn Support (Completed)
Henry is extended to support commits from the Svn revision control system. This may require significant overhaul to the existing, primarily Git-based, infrastructure. [Trello Card](https://trello.com/c/LVKLWada/187-4-preliminary-svn-support)

### Mercurial and other revision control systems (Discontinuted by Client request)
Mercurial and other systems are researched as possibilities for the future of the Henry project. Ideally, Henry will be flexible enough to easily adapt to new systems. [Trello Card](https://trello.com/c/77nih7xa/189-2-research-mercurial-hg-revision-control-system)

### Authentication of Henry back-end (Completed, enhancing)
At of the start of this sprint, Henry used Github username to verify the login of the Henry users. However, now that other revision systems are being added, the Henry back-end is transitioning to email and password authentication. [Trello Card](https://trello.com/c/Bb30x0OQ/190-1-switch-from-github-username-to-email-as-identification-for-cli)


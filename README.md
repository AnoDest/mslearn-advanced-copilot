[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/MicrosoftDocs/mslearn-advanced-copilot)

# Apply advanced GitHub Copilot techniques
Discover new ways to leverage advanced GitHub Copilot techniques within a Python repository to implement an interactive HTML form and an Application Programming Interface (API) endpoint. 
Gain more practical experience by using this repository that contains a Python Web Application that hosts a Travel Weather API.

[![Powered by Awesome Copilot](https://img.shields.io/badge/Powered_by-Awesome_Copilot-blue?logo=githubcopilot)](https://aka.ms/awesome-github-copilot)

## Run the project in Codespaces

1. Enable your [GitHub Copilot service](https://github.com/github-copilot/signup), then open [this repository with Codespaces](https://codespaces.new/MicrosoftDocs/mslearn-copilot-codespaces-python).
2. Wait for the Codespace to finish configuring. The container uses Python 3.10 and creates the project virtual environment at `/home/vscode/venv`. VS Code is configured to use that environment, and the dependencies in `requirements.txt` are available there.
3. The application starts automatically when you attach to the Codespace. The configured command runs Uvicorn with `main:app` in reload mode and listens on `0.0.0.0:8000`.
4. Open the automatically forwarded **Application** port 8000. The port is private to the Codespace; use the VS Code **Ports** view and select the preview link. The root URL redirects to the interactive API documentation at `/docs`.

### Try the city-list endpoint

The `GET /regions/{region}` endpoint returns the cities listed for a region. For example, open the following URL in the port-8000 preview:

```text
/regions/Spain
```

The response is:

```json
["Seville"]
```

### Run the tests

From the project directory in the Codespace terminal, run the existing test suite with:

```bash
pytest
```



# Legal Notices

Microsoft and any contributors grant you a license to the Microsoft documentation and other content
in this repository under the [Creative Commons Attribution 4.0 International Public License](https://creativecommons.org/licenses/by/4.0/legalcode),
see the [LICENSE](LICENSE) file, and grant you a license to any code in the repository under the [MIT License](https://opensource.org/licenses/MIT), see the
[LICENSE-CODE](LICENSE-CODE) file.

Microsoft, Windows, Microsoft Azure and/or other Microsoft products and services referenced in the documentation
may be either trademarks or registered trademarks of Microsoft in the United States and/or other countries.
The licenses for this project do not grant you rights to use any Microsoft names, logos, or trademarks.
Microsoft's general trademark guidelines can be found at http://go.microsoft.com/fwlink/?LinkID=254653.

Privacy information can be found at https://privacy.microsoft.com/en-us/

Microsoft and any contributors reserve all other rights, whether under their respective copyrights, patents,
or trademarks, whether by implication, estoppel or otherwise.

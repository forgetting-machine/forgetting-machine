# Forgetting-Machine
A Machine that forgets.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Forget about it, machine." \
  | uvx forgetting-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install forgetting-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
forgetting-machine -a multilogue.txt
```
Or:
```bash
forgetting-machine multilogue.txt > response.txt
```
Or:
```bash
forgetting-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import forgetting_machine
```

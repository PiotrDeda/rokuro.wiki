# Running Rokuro Editor from code

If you want to build/run Rokuro Editor from source, follow the instructions:

1. Create a folder for the solution with any valid solution name, e.g. "Rokuro"
2. Clone the repositories (note the changed folder names – if you clone Rokuro into "rokuro" instead, you might need to change the path manually in the `RokuroEditor.csproj`):
    - `git clone https://github.com/PiotrDeda/rokuro.git Rokuro`
    - `git clone https://github.com/PiotrDeda/rokuro-editor.git RokuroEditor`
3. Move to the RokuroEditor folder:
    - `cd RokuroEditor`
4. [Authenticate Github Packages](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry#authenticating-with-a-personal-access-token)
5. Run the editor:
    - `dotnet run`
Now that you have successfully built DolRecomp on your PC. Here's a guide on how to recompile GameCube DOLs, Wii DOLs, and even Wii U RPXs!

## Usage

### 1. GameCube:
You will first need to extract the `.dol` file from your GameCube ISO rom. This can be done using Dolphin Emulator, or, you can use DolRecomp's built-in disc extractor.

```
dolrecomp.exe extract path\to\iso extracted
dolrecomp.exe extract path\to\iso extracted
```

> Note: Currently. The Disk extractor only accepts `.iso and .wbfs`

Once you have that extracted. You can now run DolRecomp with it!

You can simply do so by using this command

```
dolrecomp.exe --gamecube path\to\main.dol build
```
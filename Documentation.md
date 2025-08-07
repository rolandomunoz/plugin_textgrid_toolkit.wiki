## View TextGrid files (TextGridEditor)

> [!NOTE]
> This command is only available in Praat releases from version 3.4.47 onward.

This command lets you load annotation and sound files from a folder directly into the TextGridEditor window. You can also use regular expressions to filter which files are displayed.

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/0513d9c9-b0cc-4312-8929-1cb285d20301" />

Once you press the `Ok` button, each pair of files will be shown on the `TextGridEditor`, one at the time. A navigation window will also appear to help you move between them.

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/97992591-1393-4ddd-99d0-a1043996b84b" />

> [!IMPORTANT]
> Sound files without corresponding TextGrid files will not be recognized by this command.

The `View TextGrid files (TextGridEditor)` command has several parameters:

| Parameter | Description |
|---|---|
| `Input folder` | The folder containing both audio and TextGrid files. Each pair of files must have the same name; otherwise, only textgrid files will be displayed. |
| `Annotation file extension` | The extension TextGrid files |
| `Sound file extension` | The extension of Sound files. It is case sensitive.. |
| `Filter TextGrid files by (regex)` | Use regular expression to filter filenames. For example, the expression `p[aeiou]pa` would match `SPK_001-papa.TextGrid`, `SPK_001-pepa.TextGrid`, `SPK_001-pipa.TextGrid` |
| `Adjust volume` | Modify the amplitude of the Sound object with the Praat command “Sound: Scale peak…”. If not checked, the sound file wii be opened as a LongSound object, saving memory resources.|

## View Sound files (TextGridEditor)

> [!IMPORTANT]
> This command is only available in Praat releases from version 3.4.47 onward.

This command lets you load sound files from a folder directly into the `SoundEditor` window. If a sound file has a corresponding `TextGrid` file, both will be shown together in the `TextGridEditor` window. You can also use regular expressions to filter which files are displayed.

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/0f0cff63-391d-49de-ac60-a0a47e662616" />

> [!IMPORTANT]
> This command does not open TextGrid files unless a corresponding sound file is present.

The `View Sound files (TextGridEditor)` command has several parameters:

| Parameter | Description |
|---|---|
| `Input folder` | The folder containing both audio and TextGrid files. Each pair of files must have the same name; otherwise, only textgrid files will be displayed. |
| `Annotation file extension` | The extension TextGrid files |
| `Sound file extension` | The extension of Sound files. It is case sensitive.. |
| `Filter TextGrid files by (regex)` | Use regular expression to filter filenames. For example, the expression `p[aeiou]pa` would match `SPK_001-papa.TextGrid`, `SPK_001-pepa.TextGrid`, `SPK_001-pipa.TextGrid` |
| `Adjust volume` | Modify the amplitude of the Sound object with the Praat command “Sound: Scale peak…”. If not checked, the sound file wii be opened as a LongSound object, saving memory resources.|

## Extract intervals as files

This command allows you to generate new audio and TextGrid files based on labeled intervals within an existing TextGrid file.

The command `Extract intervals as files` processes pairs of audio and TextGrid files—matched by filename—to extract intervals marked in a specified tier. You can filter these intervals using regular expressions and optionally include margins around each selection

> [!IMPORTANT]
> This command is only available in Praat releases from version 3.4.47 onward.

<img width="522" height="584" alt="image" src="https://github.com/user-attachments/assets/d208d055-bafa-42f0-b198-0cc4c68afc10" />

The command `Extract intervals as files` has several parameters:

| Parameter | Description |
|---|---|
| `Input folder` | Directory containing matching pairs of audio and TextGrid files. Filenames must be identical except for their extensions.|
| `Annotation file extension` | Extension of the TextGrid files (e.g., `.TextGrid`). |
| `Sound file extension` | Extension of the audio files (e.g., `.wav`). Case sensitive.|
| `Filter TextGrid files by (regex)` | A regular expression to select specific TextGrid files. |
| `Tier name` | Name of the tier containing the desired intervals. If multiple tiers have the same name, the top-level one is used.|
| `Match content (regex)` | Regular expression to match specific interval labels.|
| `Output folder` | Directory where the extracted audio and TextGrid files will be saved.|
| `Margin (sec)` | Duration of audio added before and after each extracted interval.|
| `Filename` | Output naming format using placeholders like`<filename>_<label>_R<id:00>`|
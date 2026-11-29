# Troubleshooting

## Starting and showing

| Problem | What to try |
| --- | --- |
| `START.bat` closes, or the page doesn't open | Check that port 8765 is free. Or run `tools\serve.ps1 -Port 9000` and open <http://localhost:9000>. |
| The Presentation window doesn't update | Open the controller and Presentation window from the **same address**. Don't mix `localhost` and `127.0.0.1`. |
| The clicker or arrow keys do nothing | Put a verse, hymn line or slide on the screen first, and keep that page open. |
| Everything looks reset | Use the same browser and address as before. If browser data was cleared, restore your [backup](Backup-and-Restore). |

## Video and audio

| Problem | What to try |
| --- | --- |
| Sound breaks when you change pages | Open the Presentation window. If it says *Click here once...*, click it. The Now Playing box should say **Sound: Presentation window**. |
| A large video is slow to start | Wait for **Ready**. Add large videos before the service. MP4 (H.264 video, AAC sound) at 1080p or lower works best. |
| A file is marked red, or only sound plays | The file may be damaged, half copied or unsupported. Copy it again or convert it to MP4 (H.264 video, AAC sound). |
| No sound | Check the volume and speaker button in Now Playing. If you see **Click to turn the sound back on**, click it. |

## Online lessons

| Problem | What to try |
| --- | --- |
| Lessons don't load or save | Check your internet and try again. |
| **The online library refused this** | The free daily limit or a lesson size limit may be reached. The site owner should also check that the database rules are published. |
| The edit code isn't accepted | Check each character. Dashes and capital letters don't matter. A lost code can only be reset by the site owner. |
| **Update that lesson** isn't offered | Open the lesson with **Replace all my slides**, then make your changes. |

## Other

| Problem | What to try |
| --- | --- |
| Live mode can't connect | Check internet and the key, make sure the host is sharing, and click **Test connection** on both computers. See [Live Mode](Live-Mode). |
| A `.pptx` looks different | PowerPoint import is best effort. Check and fix the slides. |
| The report message doesn't send | Check your internet, wait a little and try again. Your text stays in the box. |

## Still stuck?

Use the **Report / Message** form on the [About page](https://sbvc-new.vercel.app/about) or open a [GitHub issue](https://github.com/Mejez6603/SBVC-NEW/issues). Include:

1. What you did, step by step
2. What you expected and what happened
3. Your browser, and whether you used the online site or `START.bat`
4. A screenshot, if possible

Don't include passwords, edit codes, Live keys or private information.

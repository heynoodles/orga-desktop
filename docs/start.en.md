[Home](../README.en.md) · [简体中文](start.md)

# Take one task from a note to Agenda

## 1　Choose a test folder

Download the Windows installer (`.exe`) under **Assets** on [GitHub Releases](https://github.com/heynoodles/orga-desktop/releases). Check the [signing and verification notes](../releases/README.md#english) before running it.

Choose an empty notebook folder on first launch. You can change it in **Settings → General**. If you already use Org, read the [compatibility guide](compatibility.en.md) before opening real files.

To change the UI language, choose **Settings → General → Interface language → English**, save and restart. In Chinese, use **设置 → 通用 → 界面语言 → English → 保存**.

## 2　Write the next step

Choose **Notes**, click the pencil above the note list, name the note “Today” and press Enter. Replace the initial empty heading with these lines, keeping just one star at the start of each heading.

```org
* TODO Add a regression test for order exports
A single-day export misses the last order. Try one placed at 23:59.
* TODO Pick up my glasses on the way home
The pickup code is in my messages.
```

Press `Ctrl+S` to save. Press `Tab` on the first heading to fold or expand its notes. You can also save [the full example](../examples/day.en.org) to the test folder.

## 3　Go back to the note from Agenda

1. At the end of the first heading, type a space and `/today`. Press Enter.
2. Open **Agenda** and click the task title under today. You should land on the note about the 23:59 order.
3. Type `/done` and confirm. This one-off task leaves Agenda, but the note keeps its completion history.
4. On the second heading, try `/scheduled tomorrow`. Use Tab to complete a command or Esc to cancel.

Now try one of your own tasks. Schedule it for the day you plan to work on it. If it has a firm due date, add a deadline such as `/deadline +3d`.

See **Help → Feature Reference** in the app or [tell us where you got stuck](https://github.com/heynoodles/orga-desktop/issues/new/choose).

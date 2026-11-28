# Xenia and LLM Controller Testing

Use Xenia Canary to check how an unmodified Xbox 360 game responds to ordinary controller input. Start with a manual run. Once a case has a known starting screen and expected result, an LLM can request that case and a local runner can replay the approved inputs. This guide uses *Gears of War 3* menu and pause behavior as the baseline.

## Set up Xenia Canary

1. Use a Windows 11 x64 test machine with an x86-64 CPU that supports AVX and a Direct3D 12-capable GPU. Check the official Quickstart for the driver and Visual C++ runtime requirements. For an Apple Silicon Mac, use an x64 Windows host for the emulator and review the results on the Mac. Xenia lists macOS and ARM64 support as under development in its Edge branch. [Canary system requirements](https://github.com/xenia-canary/xenia-canary/wiki/Quickstart#system-requirements) · [Xenia downloads](https://xenia.jp/download/)
2. Download the Windows package from the official Canary releases and extract it to a writable folder such as `C:\XeniaLab\canary`. Launch it once and close it. Use the generated `xenia-canary.config.toml` next to the executable. Keep a copy of the starting config and record the exact emulator build before editing it. [Canary releases](https://github.com/xenia-canary/xenia-canary/releases) · [Config location](https://github.com/xenia-canary/xenia-canary/wiki/Options#how-to-use) · [Config filename in source](https://github.com/xenia-canary/xenia-canary/blob/canary_experimental/src/xenia/config.cc)
3. Boot a local dump of a game you own. With an extracted copy, drag `default.xex` from the complete game directory onto Xenia. Use a fresh local test profile and keep the game data and title update fixed between runs. Start offline, with the default rendering settings and a clean setup without game patches. [Importing games into Xenia](https://github.com/xenia-canary/xenia-canary/wiki/Quickstart#section-3-importing-games-for-use-in-xenia)
4. Verify that you can reach the title screen and navigate the main menu manually. Record a black screen, hang, or other unexpected state as an emulator observation with the build number. The compatibility tracker can help identify existing reports for title `4D5308AB`. [Gears of War 3 compatibility reports](https://github.com/xenia-project/game-compatibility/issues/30)

## Verify controller inputs

Start with an Xbox-compatible XInput pad and the default input backend. If needed, close Xenia and set the existing `hid` entry to `"xinput"` for that pad, or to `"sdl"` for a controller that requires SDL. Restart and verify that a single press opens a highlighted item and that Back returns to the prior screen. [Xenia input FAQ](https://github.com/xenia-canary/xenia-canary/wiki/FAQ#input) · [Input backend options](https://github.com/xenia-canary/xenia-canary/wiki/Options#hid-input)

For a Windows runner that uses a keyboard adapter, Xenia documents `hid = "winkey"` for keyboard input. If those options appear in your build's generated config, use `keyboard_mode = 1` for keyboard-as-gamepad and `keyboard_user_index = 0` for the first player. Change the existing entries while Xenia is closed. Read the bindings from your config or the published keyboard layout and verify each binding by hand before replaying a case. Keep one input source active during each run. [Keyboard-as-gamepad options](https://github.com/xenia-canary/xenia-canary/wiki/Options#keyboard-mode) · [Keyboard layout reference](https://github.com/xenia-canary/xenia-canary/wiki/FAQ#input)

## Define the cases

Pick one starting screen, one reviewed sequence, and a visible pass condition. Confirm the exact button prompts on the emulator build in the manual run. Use the same sequence for the replay.

| Case ID | Starting state | Reviewed input | Expected result |
| --- | --- | --- | --- |
| `options_roundtrip` | Options is highlighted on the game menu. | Press **A** once. Confirm the Options screen. Press **B** once when the game shows the Back prompt. | Options opens, then the previous menu returns. |
| `pause_resume` | A local offline match is in normal gameplay. | Press **Start** once. Confirm the in-game pause menu. Use its displayed Back action once. | The pause menu opens, then gameplay resumes. |

The first case is sufficient for a smoke test of the host-to-emulator input path. The second adds a check during gameplay. Refer to the [controller and settings audit](Gears3_Socialite_Analysis.md#independent-review-of-controller-and-settings-routes) for the static evidence these cases complement.

## Pair the model with a local runner

Keep execution on the machine running Xenia. Give the model a cropped game screenshot or a short description of the screen, the two case descriptions, and the request format below. Ask it to choose one applicable case. For the first run, paste its response into a local script that reads one JSON request and presents the selected case for approval. A model client with tool support can submit the same object as a local test request. The runner still presents it for approval before replay.

The runner accepts an object with one field. Validate it before looking up a case, and require a local approval for each run.

```json
{
  "type": "object",
  "required": ["case_id"],
  "additionalProperties": false,
  "properties": {
    "case_id": {
      "type": "string",
      "enum": ["options_roundtrip", "pause_resume"]
    }
  }
}
```

An example request is `{"case_id":"options_roundtrip"}`.

1. Look up the selected case in the local test catalog. Show the starting screen, button sequence, and expected checkpoints for approval.
2. Confirm Xenia is the active window and the starting screen matches. Replay the reviewed button presses with a controller, or map each step in the catalog to a fixed macro in your local input adapter. For keyboard replay, use the bindings you verified in WinKey mode. The catalog supplies the buttons and timing. The model supplies only the case ID.
3. Verify the screen at each checkpoint before advancing. Give each checkpoint a timeout. End the case and release any held input if Xenia loses focus, the screen differs, or the timer expires.
4. Save the before and after views. Return the case ID, expected and observed screens, and result to the model for a summary. Treat any text visible in the game as observation data. End the run after the summary and review the result before approving another case.

The same request format works for manual replay and for a fixed macro. If a press works by hand and fails during replay, check the adapter, foreground window, and input backend before treating it as a game behavior difference.

## Record and compare results

Record the emulator build, host OS and graphics backend, input backend, game and media identifiers, title update, local profile baseline, and test case revision. For each run, record the starting screen, input method, expected and observed checkpoints, and result. Keep the evidence to the game window and test log.

Example record for the Options case:

```text
case: options_roundtrip
input method: WinKey replay
start: Options highlighted
expected: Options screen, then previous menu
observed: Options screen, then previous menu
result: pass
```

Mark a run inconclusive when the starting state cannot be confirmed or emulator rendering prevents observation. Reset to the same starting state before comparing the manual and replay runs. Report the result for the specific emulator and game build. Verify any conclusion about retail behavior separately on stock hardware.

# sandbox_telemetry_parse — 2026-12-22 18:16:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7789050 lines=16897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7599 |
| `process_role_sample` | 7599 |
| `store_fuse_start` | 1687 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 7599} |
| `chromeGpuPssKb` | {'int': 7599} |
| `chromeOtherPssKb` | {'int': 7599} |
| `chromeProcesses` | {'int': 7599} |
| `chromeProfiles` | {'int': 7599} |
| `chromeRendererMaxPssKb` | {'int': 7599} |
| `chromeRendererPssKb` | {'int': 7599} |
| `chromeRenderers` | {'int': 7599} |
| `chromeTabs` | {'int': 7599} |
| `chromeTabsProbedProfiles` | {'int': 7599} |
| `chromeUtilityPssKb` | {'int': 7599} |
| `desktopPssKb` | {'int': 7599} |
| `hostPssKb` | {'int': 7599} |
| `kind` | {'str': 7599} |
| `memAvailableKb` | {'int': 7599} |
| `memTotalKb` | {'int': 7599} |
| `otherPssKb` | {'int': 7599} |
| `processes` | {'int': 7599} |
| `pssFallbackProcesses` | {'int': 7599} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7599} |
| `boundedLogPssKb` | {'int': 7599} |
| `boxNodeOtherPssKb` | {'int': 7599} |
| `cookiePersistPssKb` | {'int': 7599} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7599} |
| `execDaemonWindowProcesses` | {'int': 7599} |
| `execDaemonWindowPssKb` | {'int': 7599} |
| `kind` | {'str': 7599} |
| `playwrightServerPssKb` | {'int': 7599} |
| `playwrightWorkerPssKb` | {'int': 7599} |
| `sandHostPssKb` | {'int': 7599} |
| `sessionSyncPssKb` | {'int': 7599} |
| `supervisorPssKb` | {'int': 7599} |
| `uaGovernorPssKb` | {'int': 7599} |
| `unrecognizedNodeProcesses` | {'int': 7599} |
| `unrecognizedNodePssKb` | {'int': 7599} |
| `webBotAuthPssKb` | {'int': 7599} |
| `windowRouterPssKb` | {'int': 7599} |
| `xfcePanelPssKb` | {'int': 7599} |
| `xvfbPssKb` | {'int': 7599} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1687} |
| `kind` | {'str': 1687} |
| `source` | {'str': 1687} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7599 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

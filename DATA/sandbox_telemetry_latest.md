# sandbox_telemetry_parse — 2026-12-16 13:49:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3678575 lines=8035
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3586 |
| `process_role_sample` | 3586 |
| `store_fuse_start` | 853 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3586} |
| `chromeGpuPssKb` | {'int': 3586} |
| `chromeOtherPssKb` | {'int': 3586} |
| `chromeProcesses` | {'int': 3586} |
| `chromeProfiles` | {'int': 3586} |
| `chromeRendererMaxPssKb` | {'int': 3586} |
| `chromeRendererPssKb` | {'int': 3586} |
| `chromeRenderers` | {'int': 3586} |
| `chromeTabs` | {'int': 3586} |
| `chromeTabsProbedProfiles` | {'int': 3586} |
| `chromeUtilityPssKb` | {'int': 3586} |
| `desktopPssKb` | {'int': 3586} |
| `hostPssKb` | {'int': 3586} |
| `kind` | {'str': 3586} |
| `memAvailableKb` | {'int': 3586} |
| `memTotalKb` | {'int': 3586} |
| `otherPssKb` | {'int': 3586} |
| `processes` | {'int': 3586} |
| `pssFallbackProcesses` | {'int': 3586} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3586} |
| `boundedLogPssKb` | {'int': 3586} |
| `boxNodeOtherPssKb` | {'int': 3586} |
| `cookiePersistPssKb` | {'int': 3586} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3586} |
| `execDaemonWindowProcesses` | {'int': 3586} |
| `execDaemonWindowPssKb` | {'int': 3586} |
| `kind` | {'str': 3586} |
| `playwrightServerPssKb` | {'int': 3586} |
| `playwrightWorkerPssKb` | {'int': 3586} |
| `sandHostPssKb` | {'int': 3586} |
| `sessionSyncPssKb` | {'int': 3586} |
| `supervisorPssKb` | {'int': 3586} |
| `uaGovernorPssKb` | {'int': 3586} |
| `unrecognizedNodeProcesses` | {'int': 3586} |
| `unrecognizedNodePssKb` | {'int': 3586} |
| `webBotAuthPssKb` | {'int': 3586} |
| `windowRouterPssKb` | {'int': 3586} |
| `xfcePanelPssKb` | {'int': 3586} |
| `xvfbPssKb` | {'int': 3586} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 853} |
| `kind` | {'str': 853} |
| `source` | {'str': 853} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3586 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

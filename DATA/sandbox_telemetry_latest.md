# sandbox_telemetry_parse — 2026-12-15 22:46:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3040196 lines=6655
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2965 |
| `process_role_sample` | 2965 |
| `store_fuse_start` | 715 |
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
| `chromeBrowserPssKb` | {'int': 2965} |
| `chromeGpuPssKb` | {'int': 2965} |
| `chromeOtherPssKb` | {'int': 2965} |
| `chromeProcesses` | {'int': 2965} |
| `chromeProfiles` | {'int': 2965} |
| `chromeRendererMaxPssKb` | {'int': 2965} |
| `chromeRendererPssKb` | {'int': 2965} |
| `chromeRenderers` | {'int': 2965} |
| `chromeTabs` | {'int': 2965} |
| `chromeTabsProbedProfiles` | {'int': 2965} |
| `chromeUtilityPssKb` | {'int': 2965} |
| `desktopPssKb` | {'int': 2965} |
| `hostPssKb` | {'int': 2965} |
| `kind` | {'str': 2965} |
| `memAvailableKb` | {'int': 2965} |
| `memTotalKb` | {'int': 2965} |
| `otherPssKb` | {'int': 2965} |
| `processes` | {'int': 2965} |
| `pssFallbackProcesses` | {'int': 2965} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2965} |
| `boundedLogPssKb` | {'int': 2965} |
| `boxNodeOtherPssKb` | {'int': 2965} |
| `cookiePersistPssKb` | {'int': 2965} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2965} |
| `execDaemonWindowProcesses` | {'int': 2965} |
| `execDaemonWindowPssKb` | {'int': 2965} |
| `kind` | {'str': 2965} |
| `playwrightServerPssKb` | {'int': 2965} |
| `playwrightWorkerPssKb` | {'int': 2965} |
| `sandHostPssKb` | {'int': 2965} |
| `sessionSyncPssKb` | {'int': 2965} |
| `supervisorPssKb` | {'int': 2965} |
| `uaGovernorPssKb` | {'int': 2965} |
| `unrecognizedNodeProcesses` | {'int': 2965} |
| `unrecognizedNodePssKb` | {'int': 2965} |
| `webBotAuthPssKb` | {'int': 2965} |
| `windowRouterPssKb` | {'int': 2965} |
| `xfcePanelPssKb` | {'int': 2965} |
| `xvfbPssKb` | {'int': 2965} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 715} |
| `kind` | {'str': 715} |
| `source` | {'str': 715} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2965 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

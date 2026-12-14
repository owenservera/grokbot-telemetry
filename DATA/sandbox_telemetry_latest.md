# sandbox_telemetry_parse — 2026-12-14 20:48:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1912574 lines=4218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1867 |
| `process_role_sample` | 1867 |
| `store_fuse_start` | 476 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1867} |
| `chromeGpuPssKb` | {'int': 1867} |
| `chromeOtherPssKb` | {'int': 1867} |
| `chromeProcesses` | {'int': 1867} |
| `chromeProfiles` | {'int': 1867} |
| `chromeRendererMaxPssKb` | {'int': 1867} |
| `chromeRendererPssKb` | {'int': 1867} |
| `chromeRenderers` | {'int': 1867} |
| `chromeTabs` | {'int': 1867} |
| `chromeTabsProbedProfiles` | {'int': 1867} |
| `chromeUtilityPssKb` | {'int': 1867} |
| `desktopPssKb` | {'int': 1867} |
| `hostPssKb` | {'int': 1867} |
| `kind` | {'str': 1867} |
| `memAvailableKb` | {'int': 1867} |
| `memTotalKb` | {'int': 1867} |
| `otherPssKb` | {'int': 1867} |
| `processes` | {'int': 1867} |
| `pssFallbackProcesses` | {'int': 1867} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1867} |
| `boundedLogPssKb` | {'int': 1867} |
| `boxNodeOtherPssKb` | {'int': 1867} |
| `cookiePersistPssKb` | {'int': 1867} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1867} |
| `execDaemonWindowProcesses` | {'int': 1867} |
| `execDaemonWindowPssKb` | {'int': 1867} |
| `kind` | {'str': 1867} |
| `playwrightServerPssKb` | {'int': 1867} |
| `playwrightWorkerPssKb` | {'int': 1867} |
| `sandHostPssKb` | {'int': 1867} |
| `sessionSyncPssKb` | {'int': 1867} |
| `supervisorPssKb` | {'int': 1867} |
| `uaGovernorPssKb` | {'int': 1867} |
| `unrecognizedNodeProcesses` | {'int': 1867} |
| `unrecognizedNodePssKb` | {'int': 1867} |
| `webBotAuthPssKb` | {'int': 1867} |
| `windowRouterPssKb` | {'int': 1867} |
| `xfcePanelPssKb` | {'int': 1867} |
| `xvfbPssKb` | {'int': 1867} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 476} |
| `kind` | {'str': 476} |
| `source` | {'str': 476} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1867 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

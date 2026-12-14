# sandbox_telemetry_parse — 2026-12-14 21:30:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1939288 lines=4276
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1893 |
| `process_role_sample` | 1893 |
| `store_fuse_start` | 482 |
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
| `chromeBrowserPssKb` | {'int': 1893} |
| `chromeGpuPssKb` | {'int': 1893} |
| `chromeOtherPssKb` | {'int': 1893} |
| `chromeProcesses` | {'int': 1893} |
| `chromeProfiles` | {'int': 1893} |
| `chromeRendererMaxPssKb` | {'int': 1893} |
| `chromeRendererPssKb` | {'int': 1893} |
| `chromeRenderers` | {'int': 1893} |
| `chromeTabs` | {'int': 1893} |
| `chromeTabsProbedProfiles` | {'int': 1893} |
| `chromeUtilityPssKb` | {'int': 1893} |
| `desktopPssKb` | {'int': 1893} |
| `hostPssKb` | {'int': 1893} |
| `kind` | {'str': 1893} |
| `memAvailableKb` | {'int': 1893} |
| `memTotalKb` | {'int': 1893} |
| `otherPssKb` | {'int': 1893} |
| `processes` | {'int': 1893} |
| `pssFallbackProcesses` | {'int': 1893} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1893} |
| `boundedLogPssKb` | {'int': 1893} |
| `boxNodeOtherPssKb` | {'int': 1893} |
| `cookiePersistPssKb` | {'int': 1893} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1893} |
| `execDaemonWindowProcesses` | {'int': 1893} |
| `execDaemonWindowPssKb` | {'int': 1893} |
| `kind` | {'str': 1893} |
| `playwrightServerPssKb` | {'int': 1893} |
| `playwrightWorkerPssKb` | {'int': 1893} |
| `sandHostPssKb` | {'int': 1893} |
| `sessionSyncPssKb` | {'int': 1893} |
| `supervisorPssKb` | {'int': 1893} |
| `uaGovernorPssKb` | {'int': 1893} |
| `unrecognizedNodeProcesses` | {'int': 1893} |
| `unrecognizedNodePssKb` | {'int': 1893} |
| `webBotAuthPssKb` | {'int': 1893} |
| `windowRouterPssKb` | {'int': 1893} |
| `xfcePanelPssKb` | {'int': 1893} |
| `xvfbPssKb` | {'int': 1893} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 482} |
| `kind` | {'str': 482} |
| `source` | {'str': 482} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1893 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

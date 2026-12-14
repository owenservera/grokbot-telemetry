# sandbox_telemetry_parse — 2026-12-14 17:38:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1786696 lines=3939
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1745 |
| `process_role_sample` | 1745 |
| `store_fuse_start` | 441 |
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
| `chromeBrowserPssKb` | {'int': 1745} |
| `chromeGpuPssKb` | {'int': 1745} |
| `chromeOtherPssKb` | {'int': 1745} |
| `chromeProcesses` | {'int': 1745} |
| `chromeProfiles` | {'int': 1745} |
| `chromeRendererMaxPssKb` | {'int': 1745} |
| `chromeRendererPssKb` | {'int': 1745} |
| `chromeRenderers` | {'int': 1745} |
| `chromeTabs` | {'int': 1745} |
| `chromeTabsProbedProfiles` | {'int': 1745} |
| `chromeUtilityPssKb` | {'int': 1745} |
| `desktopPssKb` | {'int': 1745} |
| `hostPssKb` | {'int': 1745} |
| `kind` | {'str': 1745} |
| `memAvailableKb` | {'int': 1745} |
| `memTotalKb` | {'int': 1745} |
| `otherPssKb` | {'int': 1745} |
| `processes` | {'int': 1745} |
| `pssFallbackProcesses` | {'int': 1745} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1745} |
| `boundedLogPssKb` | {'int': 1745} |
| `boxNodeOtherPssKb` | {'int': 1745} |
| `cookiePersistPssKb` | {'int': 1745} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1745} |
| `execDaemonWindowProcesses` | {'int': 1745} |
| `execDaemonWindowPssKb` | {'int': 1745} |
| `kind` | {'str': 1745} |
| `playwrightServerPssKb` | {'int': 1745} |
| `playwrightWorkerPssKb` | {'int': 1745} |
| `sandHostPssKb` | {'int': 1745} |
| `sessionSyncPssKb` | {'int': 1745} |
| `supervisorPssKb` | {'int': 1745} |
| `uaGovernorPssKb` | {'int': 1745} |
| `unrecognizedNodeProcesses` | {'int': 1745} |
| `unrecognizedNodePssKb` | {'int': 1745} |
| `webBotAuthPssKb` | {'int': 1745} |
| `windowRouterPssKb` | {'int': 1745} |
| `xfcePanelPssKb` | {'int': 1745} |
| `xvfbPssKb` | {'int': 1745} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 441} |
| `kind` | {'str': 441} |
| `source` | {'str': 441} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1745 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

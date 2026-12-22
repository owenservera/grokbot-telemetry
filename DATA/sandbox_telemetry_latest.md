# sandbox_telemetry_parse — 2026-12-22 03:57:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7210232 lines=15635
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7036 |
| `process_role_sample` | 7036 |
| `store_fuse_start` | 1551 |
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
| `chromeBrowserPssKb` | {'int': 7036} |
| `chromeGpuPssKb` | {'int': 7036} |
| `chromeOtherPssKb` | {'int': 7036} |
| `chromeProcesses` | {'int': 7036} |
| `chromeProfiles` | {'int': 7036} |
| `chromeRendererMaxPssKb` | {'int': 7036} |
| `chromeRendererPssKb` | {'int': 7036} |
| `chromeRenderers` | {'int': 7036} |
| `chromeTabs` | {'int': 7036} |
| `chromeTabsProbedProfiles` | {'int': 7036} |
| `chromeUtilityPssKb` | {'int': 7036} |
| `desktopPssKb` | {'int': 7036} |
| `hostPssKb` | {'int': 7036} |
| `kind` | {'str': 7036} |
| `memAvailableKb` | {'int': 7036} |
| `memTotalKb` | {'int': 7036} |
| `otherPssKb` | {'int': 7036} |
| `processes` | {'int': 7036} |
| `pssFallbackProcesses` | {'int': 7036} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7036} |
| `boundedLogPssKb` | {'int': 7036} |
| `boxNodeOtherPssKb` | {'int': 7036} |
| `cookiePersistPssKb` | {'int': 7036} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7036} |
| `execDaemonWindowProcesses` | {'int': 7036} |
| `execDaemonWindowPssKb` | {'int': 7036} |
| `kind` | {'str': 7036} |
| `playwrightServerPssKb` | {'int': 7036} |
| `playwrightWorkerPssKb` | {'int': 7036} |
| `sandHostPssKb` | {'int': 7036} |
| `sessionSyncPssKb` | {'int': 7036} |
| `supervisorPssKb` | {'int': 7036} |
| `uaGovernorPssKb` | {'int': 7036} |
| `unrecognizedNodeProcesses` | {'int': 7036} |
| `unrecognizedNodePssKb` | {'int': 7036} |
| `webBotAuthPssKb` | {'int': 7036} |
| `windowRouterPssKb` | {'int': 7036} |
| `xfcePanelPssKb` | {'int': 7036} |
| `xvfbPssKb` | {'int': 7036} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1551} |
| `kind` | {'str': 1551} |
| `source` | {'str': 1551} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7036 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

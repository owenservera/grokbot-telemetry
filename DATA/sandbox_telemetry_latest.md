# sandbox_telemetry_parse — 2026-12-16 09:50:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3509304 lines=7673
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3421 |
| `process_role_sample` | 3421 |
| `store_fuse_start` | 821 |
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
| `chromeBrowserPssKb` | {'int': 3421} |
| `chromeGpuPssKb` | {'int': 3421} |
| `chromeOtherPssKb` | {'int': 3421} |
| `chromeProcesses` | {'int': 3421} |
| `chromeProfiles` | {'int': 3421} |
| `chromeRendererMaxPssKb` | {'int': 3421} |
| `chromeRendererPssKb` | {'int': 3421} |
| `chromeRenderers` | {'int': 3421} |
| `chromeTabs` | {'int': 3421} |
| `chromeTabsProbedProfiles` | {'int': 3421} |
| `chromeUtilityPssKb` | {'int': 3421} |
| `desktopPssKb` | {'int': 3421} |
| `hostPssKb` | {'int': 3421} |
| `kind` | {'str': 3421} |
| `memAvailableKb` | {'int': 3421} |
| `memTotalKb` | {'int': 3421} |
| `otherPssKb` | {'int': 3421} |
| `processes` | {'int': 3421} |
| `pssFallbackProcesses` | {'int': 3421} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3421} |
| `boundedLogPssKb` | {'int': 3421} |
| `boxNodeOtherPssKb` | {'int': 3421} |
| `cookiePersistPssKb` | {'int': 3421} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3421} |
| `execDaemonWindowProcesses` | {'int': 3421} |
| `execDaemonWindowPssKb` | {'int': 3421} |
| `kind` | {'str': 3421} |
| `playwrightServerPssKb` | {'int': 3421} |
| `playwrightWorkerPssKb` | {'int': 3421} |
| `sandHostPssKb` | {'int': 3421} |
| `sessionSyncPssKb` | {'int': 3421} |
| `supervisorPssKb` | {'int': 3421} |
| `uaGovernorPssKb` | {'int': 3421} |
| `unrecognizedNodeProcesses` | {'int': 3421} |
| `unrecognizedNodePssKb` | {'int': 3421} |
| `webBotAuthPssKb` | {'int': 3421} |
| `windowRouterPssKb` | {'int': 3421} |
| `xfcePanelPssKb` | {'int': 3421} |
| `xvfbPssKb` | {'int': 3421} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3421 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

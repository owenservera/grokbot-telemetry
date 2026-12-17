# sandbox_telemetry_parse — 2026-12-17 12:43:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4748615 lines=10314
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4630 |
| `process_role_sample` | 4630 |
| `store_fuse_start` | 1044 |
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
| `chromeBrowserPssKb` | {'int': 4630} |
| `chromeGpuPssKb` | {'int': 4630} |
| `chromeOtherPssKb` | {'int': 4630} |
| `chromeProcesses` | {'int': 4630} |
| `chromeProfiles` | {'int': 4630} |
| `chromeRendererMaxPssKb` | {'int': 4630} |
| `chromeRendererPssKb` | {'int': 4630} |
| `chromeRenderers` | {'int': 4630} |
| `chromeTabs` | {'int': 4630} |
| `chromeTabsProbedProfiles` | {'int': 4630} |
| `chromeUtilityPssKb` | {'int': 4630} |
| `desktopPssKb` | {'int': 4630} |
| `hostPssKb` | {'int': 4630} |
| `kind` | {'str': 4630} |
| `memAvailableKb` | {'int': 4630} |
| `memTotalKb` | {'int': 4630} |
| `otherPssKb` | {'int': 4630} |
| `processes` | {'int': 4630} |
| `pssFallbackProcesses` | {'int': 4630} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4630} |
| `boundedLogPssKb` | {'int': 4630} |
| `boxNodeOtherPssKb` | {'int': 4630} |
| `cookiePersistPssKb` | {'int': 4630} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4630} |
| `execDaemonWindowProcesses` | {'int': 4630} |
| `execDaemonWindowPssKb` | {'int': 4630} |
| `kind` | {'str': 4630} |
| `playwrightServerPssKb` | {'int': 4630} |
| `playwrightWorkerPssKb` | {'int': 4630} |
| `sandHostPssKb` | {'int': 4630} |
| `sessionSyncPssKb` | {'int': 4630} |
| `supervisorPssKb` | {'int': 4630} |
| `uaGovernorPssKb` | {'int': 4630} |
| `unrecognizedNodeProcesses` | {'int': 4630} |
| `unrecognizedNodePssKb` | {'int': 4630} |
| `webBotAuthPssKb` | {'int': 4630} |
| `windowRouterPssKb` | {'int': 4630} |
| `xfcePanelPssKb` | {'int': 4630} |
| `xvfbPssKb` | {'int': 4630} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1044} |
| `kind` | {'str': 1044} |
| `source` | {'str': 1044} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4630 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

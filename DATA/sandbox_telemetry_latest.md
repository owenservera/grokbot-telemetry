# sandbox_telemetry_parse — 2026-12-17 21:56:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5163659 lines=11211
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5034 |
| `process_role_sample` | 5034 |
| `store_fuse_start` | 1133 |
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
| `chromeBrowserPssKb` | {'int': 5034} |
| `chromeGpuPssKb` | {'int': 5034} |
| `chromeOtherPssKb` | {'int': 5034} |
| `chromeProcesses` | {'int': 5034} |
| `chromeProfiles` | {'int': 5034} |
| `chromeRendererMaxPssKb` | {'int': 5034} |
| `chromeRendererPssKb` | {'int': 5034} |
| `chromeRenderers` | {'int': 5034} |
| `chromeTabs` | {'int': 5034} |
| `chromeTabsProbedProfiles` | {'int': 5034} |
| `chromeUtilityPssKb` | {'int': 5034} |
| `desktopPssKb` | {'int': 5034} |
| `hostPssKb` | {'int': 5034} |
| `kind` | {'str': 5034} |
| `memAvailableKb` | {'int': 5034} |
| `memTotalKb` | {'int': 5034} |
| `otherPssKb` | {'int': 5034} |
| `processes` | {'int': 5034} |
| `pssFallbackProcesses` | {'int': 5034} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5034} |
| `boundedLogPssKb` | {'int': 5034} |
| `boxNodeOtherPssKb` | {'int': 5034} |
| `cookiePersistPssKb` | {'int': 5034} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5034} |
| `execDaemonWindowProcesses` | {'int': 5034} |
| `execDaemonWindowPssKb` | {'int': 5034} |
| `kind` | {'str': 5034} |
| `playwrightServerPssKb` | {'int': 5034} |
| `playwrightWorkerPssKb` | {'int': 5034} |
| `sandHostPssKb` | {'int': 5034} |
| `sessionSyncPssKb` | {'int': 5034} |
| `supervisorPssKb` | {'int': 5034} |
| `uaGovernorPssKb` | {'int': 5034} |
| `unrecognizedNodeProcesses` | {'int': 5034} |
| `unrecognizedNodePssKb` | {'int': 5034} |
| `webBotAuthPssKb` | {'int': 5034} |
| `windowRouterPssKb` | {'int': 5034} |
| `xfcePanelPssKb` | {'int': 5034} |
| `xvfbPssKb` | {'int': 5034} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1133} |
| `kind` | {'str': 1133} |
| `source` | {'str': 1133} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5034 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

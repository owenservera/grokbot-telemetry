# sandbox_telemetry_parse — 2026-12-21 22:25:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6975963 lines=15124
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6807 |
| `process_role_sample` | 6807 |
| `store_fuse_start` | 1498 |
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
| `chromeBrowserPssKb` | {'int': 6807} |
| `chromeGpuPssKb` | {'int': 6807} |
| `chromeOtherPssKb` | {'int': 6807} |
| `chromeProcesses` | {'int': 6807} |
| `chromeProfiles` | {'int': 6807} |
| `chromeRendererMaxPssKb` | {'int': 6807} |
| `chromeRendererPssKb` | {'int': 6807} |
| `chromeRenderers` | {'int': 6807} |
| `chromeTabs` | {'int': 6807} |
| `chromeTabsProbedProfiles` | {'int': 6807} |
| `chromeUtilityPssKb` | {'int': 6807} |
| `desktopPssKb` | {'int': 6807} |
| `hostPssKb` | {'int': 6807} |
| `kind` | {'str': 6807} |
| `memAvailableKb` | {'int': 6807} |
| `memTotalKb` | {'int': 6807} |
| `otherPssKb` | {'int': 6807} |
| `processes` | {'int': 6807} |
| `pssFallbackProcesses` | {'int': 6807} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6807} |
| `boundedLogPssKb` | {'int': 6807} |
| `boxNodeOtherPssKb` | {'int': 6807} |
| `cookiePersistPssKb` | {'int': 6807} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6807} |
| `execDaemonWindowProcesses` | {'int': 6807} |
| `execDaemonWindowPssKb` | {'int': 6807} |
| `kind` | {'str': 6807} |
| `playwrightServerPssKb` | {'int': 6807} |
| `playwrightWorkerPssKb` | {'int': 6807} |
| `sandHostPssKb` | {'int': 6807} |
| `sessionSyncPssKb` | {'int': 6807} |
| `supervisorPssKb` | {'int': 6807} |
| `uaGovernorPssKb` | {'int': 6807} |
| `unrecognizedNodeProcesses` | {'int': 6807} |
| `unrecognizedNodePssKb` | {'int': 6807} |
| `webBotAuthPssKb` | {'int': 6807} |
| `windowRouterPssKb` | {'int': 6807} |
| `xfcePanelPssKb` | {'int': 6807} |
| `xvfbPssKb` | {'int': 6807} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1498} |
| `kind` | {'str': 1498} |
| `source` | {'str': 1498} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6807 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

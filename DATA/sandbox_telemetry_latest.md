# sandbox_telemetry_parse — 2026-12-14 15:53:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1707726 lines=3770
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1668 |
| `process_role_sample` | 1668 |
| `store_fuse_start` | 426 |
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
| `chromeBrowserPssKb` | {'int': 1668} |
| `chromeGpuPssKb` | {'int': 1668} |
| `chromeOtherPssKb` | {'int': 1668} |
| `chromeProcesses` | {'int': 1668} |
| `chromeProfiles` | {'int': 1668} |
| `chromeRendererMaxPssKb` | {'int': 1668} |
| `chromeRendererPssKb` | {'int': 1668} |
| `chromeRenderers` | {'int': 1668} |
| `chromeTabs` | {'int': 1668} |
| `chromeTabsProbedProfiles` | {'int': 1668} |
| `chromeUtilityPssKb` | {'int': 1668} |
| `desktopPssKb` | {'int': 1668} |
| `hostPssKb` | {'int': 1668} |
| `kind` | {'str': 1668} |
| `memAvailableKb` | {'int': 1668} |
| `memTotalKb` | {'int': 1668} |
| `otherPssKb` | {'int': 1668} |
| `processes` | {'int': 1668} |
| `pssFallbackProcesses` | {'int': 1668} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1668} |
| `boundedLogPssKb` | {'int': 1668} |
| `boxNodeOtherPssKb` | {'int': 1668} |
| `cookiePersistPssKb` | {'int': 1668} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1668} |
| `execDaemonWindowProcesses` | {'int': 1668} |
| `execDaemonWindowPssKb` | {'int': 1668} |
| `kind` | {'str': 1668} |
| `playwrightServerPssKb` | {'int': 1668} |
| `playwrightWorkerPssKb` | {'int': 1668} |
| `sandHostPssKb` | {'int': 1668} |
| `sessionSyncPssKb` | {'int': 1668} |
| `supervisorPssKb` | {'int': 1668} |
| `uaGovernorPssKb` | {'int': 1668} |
| `unrecognizedNodeProcesses` | {'int': 1668} |
| `unrecognizedNodePssKb` | {'int': 1668} |
| `webBotAuthPssKb` | {'int': 1668} |
| `windowRouterPssKb` | {'int': 1668} |
| `xfcePanelPssKb` | {'int': 1668} |
| `xvfbPssKb` | {'int': 1668} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 426} |
| `kind` | {'str': 426} |
| `source` | {'str': 426} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1668 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

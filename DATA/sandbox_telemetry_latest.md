# sandbox_telemetry_parse — 2026-12-16 01:35:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3161761 lines=6921
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3083 |
| `process_role_sample` | 3083 |
| `store_fuse_start` | 745 |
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
| `chromeBrowserPssKb` | {'int': 3083} |
| `chromeGpuPssKb` | {'int': 3083} |
| `chromeOtherPssKb` | {'int': 3083} |
| `chromeProcesses` | {'int': 3083} |
| `chromeProfiles` | {'int': 3083} |
| `chromeRendererMaxPssKb` | {'int': 3083} |
| `chromeRendererPssKb` | {'int': 3083} |
| `chromeRenderers` | {'int': 3083} |
| `chromeTabs` | {'int': 3083} |
| `chromeTabsProbedProfiles` | {'int': 3083} |
| `chromeUtilityPssKb` | {'int': 3083} |
| `desktopPssKb` | {'int': 3083} |
| `hostPssKb` | {'int': 3083} |
| `kind` | {'str': 3083} |
| `memAvailableKb` | {'int': 3083} |
| `memTotalKb` | {'int': 3083} |
| `otherPssKb` | {'int': 3083} |
| `processes` | {'int': 3083} |
| `pssFallbackProcesses` | {'int': 3083} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3083} |
| `boundedLogPssKb` | {'int': 3083} |
| `boxNodeOtherPssKb` | {'int': 3083} |
| `cookiePersistPssKb` | {'int': 3083} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3083} |
| `execDaemonWindowProcesses` | {'int': 3083} |
| `execDaemonWindowPssKb` | {'int': 3083} |
| `kind` | {'str': 3083} |
| `playwrightServerPssKb` | {'int': 3083} |
| `playwrightWorkerPssKb` | {'int': 3083} |
| `sandHostPssKb` | {'int': 3083} |
| `sessionSyncPssKb` | {'int': 3083} |
| `supervisorPssKb` | {'int': 3083} |
| `uaGovernorPssKb` | {'int': 3083} |
| `unrecognizedNodeProcesses` | {'int': 3083} |
| `unrecognizedNodePssKb` | {'int': 3083} |
| `webBotAuthPssKb` | {'int': 3083} |
| `windowRouterPssKb` | {'int': 3083} |
| `xfcePanelPssKb` | {'int': 3083} |
| `xvfbPssKb` | {'int': 3083} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 745} |
| `kind` | {'str': 745} |
| `source` | {'str': 745} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3083 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

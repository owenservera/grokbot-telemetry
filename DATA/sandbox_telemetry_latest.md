# sandbox_telemetry_parse — 2026-12-21 21:52:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6949509 lines=15068
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6781 |
| `process_role_sample` | 6781 |
| `store_fuse_start` | 1494 |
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
| `chromeBrowserPssKb` | {'int': 6781} |
| `chromeGpuPssKb` | {'int': 6781} |
| `chromeOtherPssKb` | {'int': 6781} |
| `chromeProcesses` | {'int': 6781} |
| `chromeProfiles` | {'int': 6781} |
| `chromeRendererMaxPssKb` | {'int': 6781} |
| `chromeRendererPssKb` | {'int': 6781} |
| `chromeRenderers` | {'int': 6781} |
| `chromeTabs` | {'int': 6781} |
| `chromeTabsProbedProfiles` | {'int': 6781} |
| `chromeUtilityPssKb` | {'int': 6781} |
| `desktopPssKb` | {'int': 6781} |
| `hostPssKb` | {'int': 6781} |
| `kind` | {'str': 6781} |
| `memAvailableKb` | {'int': 6781} |
| `memTotalKb` | {'int': 6781} |
| `otherPssKb` | {'int': 6781} |
| `processes` | {'int': 6781} |
| `pssFallbackProcesses` | {'int': 6781} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6781} |
| `boundedLogPssKb` | {'int': 6781} |
| `boxNodeOtherPssKb` | {'int': 6781} |
| `cookiePersistPssKb` | {'int': 6781} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6781} |
| `execDaemonWindowProcesses` | {'int': 6781} |
| `execDaemonWindowPssKb` | {'int': 6781} |
| `kind` | {'str': 6781} |
| `playwrightServerPssKb` | {'int': 6781} |
| `playwrightWorkerPssKb` | {'int': 6781} |
| `sandHostPssKb` | {'int': 6781} |
| `sessionSyncPssKb` | {'int': 6781} |
| `supervisorPssKb` | {'int': 6781} |
| `uaGovernorPssKb` | {'int': 6781} |
| `unrecognizedNodeProcesses` | {'int': 6781} |
| `unrecognizedNodePssKb` | {'int': 6781} |
| `webBotAuthPssKb` | {'int': 6781} |
| `windowRouterPssKb` | {'int': 6781} |
| `xfcePanelPssKb` | {'int': 6781} |
| `xvfbPssKb` | {'int': 6781} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1494} |
| `kind` | {'str': 1494} |
| `source` | {'str': 1494} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6781 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

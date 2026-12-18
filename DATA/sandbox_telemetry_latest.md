# sandbox_telemetry_parse — 2026-12-18 02:13:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5347885 lines=11603
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5214 |
| `process_role_sample` | 5214 |
| `store_fuse_start` | 1165 |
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
| `chromeBrowserPssKb` | {'int': 5214} |
| `chromeGpuPssKb` | {'int': 5214} |
| `chromeOtherPssKb` | {'int': 5214} |
| `chromeProcesses` | {'int': 5214} |
| `chromeProfiles` | {'int': 5214} |
| `chromeRendererMaxPssKb` | {'int': 5214} |
| `chromeRendererPssKb` | {'int': 5214} |
| `chromeRenderers` | {'int': 5214} |
| `chromeTabs` | {'int': 5214} |
| `chromeTabsProbedProfiles` | {'int': 5214} |
| `chromeUtilityPssKb` | {'int': 5214} |
| `desktopPssKb` | {'int': 5214} |
| `hostPssKb` | {'int': 5214} |
| `kind` | {'str': 5214} |
| `memAvailableKb` | {'int': 5214} |
| `memTotalKb` | {'int': 5214} |
| `otherPssKb` | {'int': 5214} |
| `processes` | {'int': 5214} |
| `pssFallbackProcesses` | {'int': 5214} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5214} |
| `boundedLogPssKb` | {'int': 5214} |
| `boxNodeOtherPssKb` | {'int': 5214} |
| `cookiePersistPssKb` | {'int': 5214} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5214} |
| `execDaemonWindowProcesses` | {'int': 5214} |
| `execDaemonWindowPssKb` | {'int': 5214} |
| `kind` | {'str': 5214} |
| `playwrightServerPssKb` | {'int': 5214} |
| `playwrightWorkerPssKb` | {'int': 5214} |
| `sandHostPssKb` | {'int': 5214} |
| `sessionSyncPssKb` | {'int': 5214} |
| `supervisorPssKb` | {'int': 5214} |
| `uaGovernorPssKb` | {'int': 5214} |
| `unrecognizedNodeProcesses` | {'int': 5214} |
| `unrecognizedNodePssKb` | {'int': 5214} |
| `webBotAuthPssKb` | {'int': 5214} |
| `windowRouterPssKb` | {'int': 5214} |
| `xfcePanelPssKb` | {'int': 5214} |
| `xvfbPssKb` | {'int': 5214} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1165} |
| `kind` | {'str': 1165} |
| `source` | {'str': 1165} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5214 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

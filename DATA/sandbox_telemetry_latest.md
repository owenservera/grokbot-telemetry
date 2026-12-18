# sandbox_telemetry_parse — 2026-12-18 17:39:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6000379 lines=13022
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5852 |
| `process_role_sample` | 5852 |
| `store_fuse_start` | 1308 |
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
| `chromeBrowserPssKb` | {'int': 5852} |
| `chromeGpuPssKb` | {'int': 5852} |
| `chromeOtherPssKb` | {'int': 5852} |
| `chromeProcesses` | {'int': 5852} |
| `chromeProfiles` | {'int': 5852} |
| `chromeRendererMaxPssKb` | {'int': 5852} |
| `chromeRendererPssKb` | {'int': 5852} |
| `chromeRenderers` | {'int': 5852} |
| `chromeTabs` | {'int': 5852} |
| `chromeTabsProbedProfiles` | {'int': 5852} |
| `chromeUtilityPssKb` | {'int': 5852} |
| `desktopPssKb` | {'int': 5852} |
| `hostPssKb` | {'int': 5852} |
| `kind` | {'str': 5852} |
| `memAvailableKb` | {'int': 5852} |
| `memTotalKb` | {'int': 5852} |
| `otherPssKb` | {'int': 5852} |
| `processes` | {'int': 5852} |
| `pssFallbackProcesses` | {'int': 5852} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5852} |
| `boundedLogPssKb` | {'int': 5852} |
| `boxNodeOtherPssKb` | {'int': 5852} |
| `cookiePersistPssKb` | {'int': 5852} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5852} |
| `execDaemonWindowProcesses` | {'int': 5852} |
| `execDaemonWindowPssKb` | {'int': 5852} |
| `kind` | {'str': 5852} |
| `playwrightServerPssKb` | {'int': 5852} |
| `playwrightWorkerPssKb` | {'int': 5852} |
| `sandHostPssKb` | {'int': 5852} |
| `sessionSyncPssKb` | {'int': 5852} |
| `supervisorPssKb` | {'int': 5852} |
| `uaGovernorPssKb` | {'int': 5852} |
| `unrecognizedNodeProcesses` | {'int': 5852} |
| `unrecognizedNodePssKb` | {'int': 5852} |
| `webBotAuthPssKb` | {'int': 5852} |
| `windowRouterPssKb` | {'int': 5852} |
| `xfcePanelPssKb` | {'int': 5852} |
| `xvfbPssKb` | {'int': 5852} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1308} |
| `kind` | {'str': 1308} |
| `source` | {'str': 1308} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5852 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

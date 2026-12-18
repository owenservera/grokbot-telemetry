# sandbox_telemetry_parse — 2026-12-18 14:11:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5862999 lines=12719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5718 |
| `process_role_sample` | 5718 |
| `store_fuse_start` | 1273 |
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
| `chromeBrowserPssKb` | {'int': 5718} |
| `chromeGpuPssKb` | {'int': 5718} |
| `chromeOtherPssKb` | {'int': 5718} |
| `chromeProcesses` | {'int': 5718} |
| `chromeProfiles` | {'int': 5718} |
| `chromeRendererMaxPssKb` | {'int': 5718} |
| `chromeRendererPssKb` | {'int': 5718} |
| `chromeRenderers` | {'int': 5718} |
| `chromeTabs` | {'int': 5718} |
| `chromeTabsProbedProfiles` | {'int': 5718} |
| `chromeUtilityPssKb` | {'int': 5718} |
| `desktopPssKb` | {'int': 5718} |
| `hostPssKb` | {'int': 5718} |
| `kind` | {'str': 5718} |
| `memAvailableKb` | {'int': 5718} |
| `memTotalKb` | {'int': 5718} |
| `otherPssKb` | {'int': 5718} |
| `processes` | {'int': 5718} |
| `pssFallbackProcesses` | {'int': 5718} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5718} |
| `boundedLogPssKb` | {'int': 5718} |
| `boxNodeOtherPssKb` | {'int': 5718} |
| `cookiePersistPssKb` | {'int': 5718} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5718} |
| `execDaemonWindowProcesses` | {'int': 5718} |
| `execDaemonWindowPssKb` | {'int': 5718} |
| `kind` | {'str': 5718} |
| `playwrightServerPssKb` | {'int': 5718} |
| `playwrightWorkerPssKb` | {'int': 5718} |
| `sandHostPssKb` | {'int': 5718} |
| `sessionSyncPssKb` | {'int': 5718} |
| `supervisorPssKb` | {'int': 5718} |
| `uaGovernorPssKb` | {'int': 5718} |
| `unrecognizedNodeProcesses` | {'int': 5718} |
| `unrecognizedNodePssKb` | {'int': 5718} |
| `webBotAuthPssKb` | {'int': 5718} |
| `windowRouterPssKb` | {'int': 5718} |
| `xfcePanelPssKb` | {'int': 5718} |
| `xvfbPssKb` | {'int': 5718} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1273} |
| `kind` | {'str': 1273} |
| `source` | {'str': 1273} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5718 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

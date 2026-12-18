# sandbox_telemetry_parse — 2026-12-18 07:57:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5600203 lines=12149
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5461 |
| `process_role_sample` | 5461 |
| `store_fuse_start` | 1217 |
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
| `chromeBrowserPssKb` | {'int': 5461} |
| `chromeGpuPssKb` | {'int': 5461} |
| `chromeOtherPssKb` | {'int': 5461} |
| `chromeProcesses` | {'int': 5461} |
| `chromeProfiles` | {'int': 5461} |
| `chromeRendererMaxPssKb` | {'int': 5461} |
| `chromeRendererPssKb` | {'int': 5461} |
| `chromeRenderers` | {'int': 5461} |
| `chromeTabs` | {'int': 5461} |
| `chromeTabsProbedProfiles` | {'int': 5461} |
| `chromeUtilityPssKb` | {'int': 5461} |
| `desktopPssKb` | {'int': 5461} |
| `hostPssKb` | {'int': 5461} |
| `kind` | {'str': 5461} |
| `memAvailableKb` | {'int': 5461} |
| `memTotalKb` | {'int': 5461} |
| `otherPssKb` | {'int': 5461} |
| `processes` | {'int': 5461} |
| `pssFallbackProcesses` | {'int': 5461} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5461} |
| `boundedLogPssKb` | {'int': 5461} |
| `boxNodeOtherPssKb` | {'int': 5461} |
| `cookiePersistPssKb` | {'int': 5461} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5461} |
| `execDaemonWindowProcesses` | {'int': 5461} |
| `execDaemonWindowPssKb` | {'int': 5461} |
| `kind` | {'str': 5461} |
| `playwrightServerPssKb` | {'int': 5461} |
| `playwrightWorkerPssKb` | {'int': 5461} |
| `sandHostPssKb` | {'int': 5461} |
| `sessionSyncPssKb` | {'int': 5461} |
| `supervisorPssKb` | {'int': 5461} |
| `uaGovernorPssKb` | {'int': 5461} |
| `unrecognizedNodeProcesses` | {'int': 5461} |
| `unrecognizedNodePssKb` | {'int': 5461} |
| `webBotAuthPssKb` | {'int': 5461} |
| `windowRouterPssKb` | {'int': 5461} |
| `xfcePanelPssKb` | {'int': 5461} |
| `xvfbPssKb` | {'int': 5461} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1217} |
| `kind` | {'str': 1217} |
| `source` | {'str': 1217} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5461 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

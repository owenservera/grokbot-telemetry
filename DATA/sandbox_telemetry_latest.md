# sandbox_telemetry_parse — 2026-12-14 23:31:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2028375 lines=4466
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1980 |
| `process_role_sample` | 1980 |
| `store_fuse_start` | 498 |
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
| `chromeBrowserPssKb` | {'int': 1980} |
| `chromeGpuPssKb` | {'int': 1980} |
| `chromeOtherPssKb` | {'int': 1980} |
| `chromeProcesses` | {'int': 1980} |
| `chromeProfiles` | {'int': 1980} |
| `chromeRendererMaxPssKb` | {'int': 1980} |
| `chromeRendererPssKb` | {'int': 1980} |
| `chromeRenderers` | {'int': 1980} |
| `chromeTabs` | {'int': 1980} |
| `chromeTabsProbedProfiles` | {'int': 1980} |
| `chromeUtilityPssKb` | {'int': 1980} |
| `desktopPssKb` | {'int': 1980} |
| `hostPssKb` | {'int': 1980} |
| `kind` | {'str': 1980} |
| `memAvailableKb` | {'int': 1980} |
| `memTotalKb` | {'int': 1980} |
| `otherPssKb` | {'int': 1980} |
| `processes` | {'int': 1980} |
| `pssFallbackProcesses` | {'int': 1980} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1980} |
| `boundedLogPssKb` | {'int': 1980} |
| `boxNodeOtherPssKb` | {'int': 1980} |
| `cookiePersistPssKb` | {'int': 1980} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1980} |
| `execDaemonWindowProcesses` | {'int': 1980} |
| `execDaemonWindowPssKb` | {'int': 1980} |
| `kind` | {'str': 1980} |
| `playwrightServerPssKb` | {'int': 1980} |
| `playwrightWorkerPssKb` | {'int': 1980} |
| `sandHostPssKb` | {'int': 1980} |
| `sessionSyncPssKb` | {'int': 1980} |
| `supervisorPssKb` | {'int': 1980} |
| `uaGovernorPssKb` | {'int': 1980} |
| `unrecognizedNodeProcesses` | {'int': 1980} |
| `unrecognizedNodePssKb` | {'int': 1980} |
| `webBotAuthPssKb` | {'int': 1980} |
| `windowRouterPssKb` | {'int': 1980} |
| `xfcePanelPssKb` | {'int': 1980} |
| `xvfbPssKb` | {'int': 1980} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 498} |
| `kind` | {'str': 498} |
| `source` | {'str': 498} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1980 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

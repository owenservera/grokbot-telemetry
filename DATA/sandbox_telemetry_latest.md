# sandbox_telemetry_parse — 2026-12-22 04:02:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7213324 lines=15642
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7039 |
| `process_role_sample` | 7039 |
| `store_fuse_start` | 1552 |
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
| `chromeBrowserPssKb` | {'int': 7039} |
| `chromeGpuPssKb` | {'int': 7039} |
| `chromeOtherPssKb` | {'int': 7039} |
| `chromeProcesses` | {'int': 7039} |
| `chromeProfiles` | {'int': 7039} |
| `chromeRendererMaxPssKb` | {'int': 7039} |
| `chromeRendererPssKb` | {'int': 7039} |
| `chromeRenderers` | {'int': 7039} |
| `chromeTabs` | {'int': 7039} |
| `chromeTabsProbedProfiles` | {'int': 7039} |
| `chromeUtilityPssKb` | {'int': 7039} |
| `desktopPssKb` | {'int': 7039} |
| `hostPssKb` | {'int': 7039} |
| `kind` | {'str': 7039} |
| `memAvailableKb` | {'int': 7039} |
| `memTotalKb` | {'int': 7039} |
| `otherPssKb` | {'int': 7039} |
| `processes` | {'int': 7039} |
| `pssFallbackProcesses` | {'int': 7039} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7039} |
| `boundedLogPssKb` | {'int': 7039} |
| `boxNodeOtherPssKb` | {'int': 7039} |
| `cookiePersistPssKb` | {'int': 7039} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7039} |
| `execDaemonWindowProcesses` | {'int': 7039} |
| `execDaemonWindowPssKb` | {'int': 7039} |
| `kind` | {'str': 7039} |
| `playwrightServerPssKb` | {'int': 7039} |
| `playwrightWorkerPssKb` | {'int': 7039} |
| `sandHostPssKb` | {'int': 7039} |
| `sessionSyncPssKb` | {'int': 7039} |
| `supervisorPssKb` | {'int': 7039} |
| `uaGovernorPssKb` | {'int': 7039} |
| `unrecognizedNodeProcesses` | {'int': 7039} |
| `unrecognizedNodePssKb` | {'int': 7039} |
| `webBotAuthPssKb` | {'int': 7039} |
| `windowRouterPssKb` | {'int': 7039} |
| `xfcePanelPssKb` | {'int': 7039} |
| `xvfbPssKb` | {'int': 7039} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1552} |
| `kind` | {'str': 1552} |
| `source` | {'str': 1552} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7039 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

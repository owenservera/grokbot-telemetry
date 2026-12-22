# sandbox_telemetry_parse — 2026-12-22 04:21:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7228634 lines=15675
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7054 |
| `process_role_sample` | 7054 |
| `store_fuse_start` | 1555 |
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
| `chromeBrowserPssKb` | {'int': 7054} |
| `chromeGpuPssKb` | {'int': 7054} |
| `chromeOtherPssKb` | {'int': 7054} |
| `chromeProcesses` | {'int': 7054} |
| `chromeProfiles` | {'int': 7054} |
| `chromeRendererMaxPssKb` | {'int': 7054} |
| `chromeRendererPssKb` | {'int': 7054} |
| `chromeRenderers` | {'int': 7054} |
| `chromeTabs` | {'int': 7054} |
| `chromeTabsProbedProfiles` | {'int': 7054} |
| `chromeUtilityPssKb` | {'int': 7054} |
| `desktopPssKb` | {'int': 7054} |
| `hostPssKb` | {'int': 7054} |
| `kind` | {'str': 7054} |
| `memAvailableKb` | {'int': 7054} |
| `memTotalKb` | {'int': 7054} |
| `otherPssKb` | {'int': 7054} |
| `processes` | {'int': 7054} |
| `pssFallbackProcesses` | {'int': 7054} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7054} |
| `boundedLogPssKb` | {'int': 7054} |
| `boxNodeOtherPssKb` | {'int': 7054} |
| `cookiePersistPssKb` | {'int': 7054} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7054} |
| `execDaemonWindowProcesses` | {'int': 7054} |
| `execDaemonWindowPssKb` | {'int': 7054} |
| `kind` | {'str': 7054} |
| `playwrightServerPssKb` | {'int': 7054} |
| `playwrightWorkerPssKb` | {'int': 7054} |
| `sandHostPssKb` | {'int': 7054} |
| `sessionSyncPssKb` | {'int': 7054} |
| `supervisorPssKb` | {'int': 7054} |
| `uaGovernorPssKb` | {'int': 7054} |
| `unrecognizedNodeProcesses` | {'int': 7054} |
| `unrecognizedNodePssKb` | {'int': 7054} |
| `webBotAuthPssKb` | {'int': 7054} |
| `windowRouterPssKb` | {'int': 7054} |
| `xfcePanelPssKb` | {'int': 7054} |
| `xvfbPssKb` | {'int': 7054} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1555} |
| `kind` | {'str': 1555} |
| `source` | {'str': 1555} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7054 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

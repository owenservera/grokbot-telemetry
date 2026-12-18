# sandbox_telemetry_parse — 2026-12-18 15:58:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5932515 lines=12870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5786 |
| `process_role_sample` | 5786 |
| `store_fuse_start` | 1288 |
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
| `chromeBrowserPssKb` | {'int': 5786} |
| `chromeGpuPssKb` | {'int': 5786} |
| `chromeOtherPssKb` | {'int': 5786} |
| `chromeProcesses` | {'int': 5786} |
| `chromeProfiles` | {'int': 5786} |
| `chromeRendererMaxPssKb` | {'int': 5786} |
| `chromeRendererPssKb` | {'int': 5786} |
| `chromeRenderers` | {'int': 5786} |
| `chromeTabs` | {'int': 5786} |
| `chromeTabsProbedProfiles` | {'int': 5786} |
| `chromeUtilityPssKb` | {'int': 5786} |
| `desktopPssKb` | {'int': 5786} |
| `hostPssKb` | {'int': 5786} |
| `kind` | {'str': 5786} |
| `memAvailableKb` | {'int': 5786} |
| `memTotalKb` | {'int': 5786} |
| `otherPssKb` | {'int': 5786} |
| `processes` | {'int': 5786} |
| `pssFallbackProcesses` | {'int': 5786} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5786} |
| `boundedLogPssKb` | {'int': 5786} |
| `boxNodeOtherPssKb` | {'int': 5786} |
| `cookiePersistPssKb` | {'int': 5786} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5786} |
| `execDaemonWindowProcesses` | {'int': 5786} |
| `execDaemonWindowPssKb` | {'int': 5786} |
| `kind` | {'str': 5786} |
| `playwrightServerPssKb` | {'int': 5786} |
| `playwrightWorkerPssKb` | {'int': 5786} |
| `sandHostPssKb` | {'int': 5786} |
| `sessionSyncPssKb` | {'int': 5786} |
| `supervisorPssKb` | {'int': 5786} |
| `uaGovernorPssKb` | {'int': 5786} |
| `unrecognizedNodeProcesses` | {'int': 5786} |
| `unrecognizedNodePssKb` | {'int': 5786} |
| `webBotAuthPssKb` | {'int': 5786} |
| `windowRouterPssKb` | {'int': 5786} |
| `xfcePanelPssKb` | {'int': 5786} |
| `xvfbPssKb` | {'int': 5786} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1288} |
| `kind` | {'str': 1288} |
| `source` | {'str': 1288} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5786 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

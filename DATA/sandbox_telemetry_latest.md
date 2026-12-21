# sandbox_telemetry_parse — 2026-12-21 15:44:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6681326 lines=14495
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6518 |
| `process_role_sample` | 6518 |
| `store_fuse_start` | 1447 |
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
| `chromeBrowserPssKb` | {'int': 6518} |
| `chromeGpuPssKb` | {'int': 6518} |
| `chromeOtherPssKb` | {'int': 6518} |
| `chromeProcesses` | {'int': 6518} |
| `chromeProfiles` | {'int': 6518} |
| `chromeRendererMaxPssKb` | {'int': 6518} |
| `chromeRendererPssKb` | {'int': 6518} |
| `chromeRenderers` | {'int': 6518} |
| `chromeTabs` | {'int': 6518} |
| `chromeTabsProbedProfiles` | {'int': 6518} |
| `chromeUtilityPssKb` | {'int': 6518} |
| `desktopPssKb` | {'int': 6518} |
| `hostPssKb` | {'int': 6518} |
| `kind` | {'str': 6518} |
| `memAvailableKb` | {'int': 6518} |
| `memTotalKb` | {'int': 6518} |
| `otherPssKb` | {'int': 6518} |
| `processes` | {'int': 6518} |
| `pssFallbackProcesses` | {'int': 6518} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6518} |
| `boundedLogPssKb` | {'int': 6518} |
| `boxNodeOtherPssKb` | {'int': 6518} |
| `cookiePersistPssKb` | {'int': 6518} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6518} |
| `execDaemonWindowProcesses` | {'int': 6518} |
| `execDaemonWindowPssKb` | {'int': 6518} |
| `kind` | {'str': 6518} |
| `playwrightServerPssKb` | {'int': 6518} |
| `playwrightWorkerPssKb` | {'int': 6518} |
| `sandHostPssKb` | {'int': 6518} |
| `sessionSyncPssKb` | {'int': 6518} |
| `supervisorPssKb` | {'int': 6518} |
| `uaGovernorPssKb` | {'int': 6518} |
| `unrecognizedNodeProcesses` | {'int': 6518} |
| `unrecognizedNodePssKb` | {'int': 6518} |
| `webBotAuthPssKb` | {'int': 6518} |
| `windowRouterPssKb` | {'int': 6518} |
| `xfcePanelPssKb` | {'int': 6518} |
| `xvfbPssKb` | {'int': 6518} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1447} |
| `kind` | {'str': 1447} |
| `source` | {'str': 1447} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6518 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

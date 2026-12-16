# sandbox_telemetry_parse — 2026-12-16 15:39:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3768543 lines=8224
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3674 |
| `process_role_sample` | 3674 |
| `store_fuse_start` | 866 |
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
| `chromeBrowserPssKb` | {'int': 3674} |
| `chromeGpuPssKb` | {'int': 3674} |
| `chromeOtherPssKb` | {'int': 3674} |
| `chromeProcesses` | {'int': 3674} |
| `chromeProfiles` | {'int': 3674} |
| `chromeRendererMaxPssKb` | {'int': 3674} |
| `chromeRendererPssKb` | {'int': 3674} |
| `chromeRenderers` | {'int': 3674} |
| `chromeTabs` | {'int': 3674} |
| `chromeTabsProbedProfiles` | {'int': 3674} |
| `chromeUtilityPssKb` | {'int': 3674} |
| `desktopPssKb` | {'int': 3674} |
| `hostPssKb` | {'int': 3674} |
| `kind` | {'str': 3674} |
| `memAvailableKb` | {'int': 3674} |
| `memTotalKb` | {'int': 3674} |
| `otherPssKb` | {'int': 3674} |
| `processes` | {'int': 3674} |
| `pssFallbackProcesses` | {'int': 3674} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3674} |
| `boundedLogPssKb` | {'int': 3674} |
| `boxNodeOtherPssKb` | {'int': 3674} |
| `cookiePersistPssKb` | {'int': 3674} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3674} |
| `execDaemonWindowProcesses` | {'int': 3674} |
| `execDaemonWindowPssKb` | {'int': 3674} |
| `kind` | {'str': 3674} |
| `playwrightServerPssKb` | {'int': 3674} |
| `playwrightWorkerPssKb` | {'int': 3674} |
| `sandHostPssKb` | {'int': 3674} |
| `sessionSyncPssKb` | {'int': 3674} |
| `supervisorPssKb` | {'int': 3674} |
| `uaGovernorPssKb` | {'int': 3674} |
| `unrecognizedNodeProcesses` | {'int': 3674} |
| `unrecognizedNodePssKb` | {'int': 3674} |
| `webBotAuthPssKb` | {'int': 3674} |
| `windowRouterPssKb` | {'int': 3674} |
| `xfcePanelPssKb` | {'int': 3674} |
| `xvfbPssKb` | {'int': 3674} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 866} |
| `kind` | {'str': 866} |
| `source` | {'str': 866} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3674 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

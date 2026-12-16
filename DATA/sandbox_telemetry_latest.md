# sandbox_telemetry_parse — 2026-12-16 01:28:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3157640 lines=6912
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3079 |
| `process_role_sample` | 3079 |
| `store_fuse_start` | 744 |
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
| `chromeBrowserPssKb` | {'int': 3079} |
| `chromeGpuPssKb` | {'int': 3079} |
| `chromeOtherPssKb` | {'int': 3079} |
| `chromeProcesses` | {'int': 3079} |
| `chromeProfiles` | {'int': 3079} |
| `chromeRendererMaxPssKb` | {'int': 3079} |
| `chromeRendererPssKb` | {'int': 3079} |
| `chromeRenderers` | {'int': 3079} |
| `chromeTabs` | {'int': 3079} |
| `chromeTabsProbedProfiles` | {'int': 3079} |
| `chromeUtilityPssKb` | {'int': 3079} |
| `desktopPssKb` | {'int': 3079} |
| `hostPssKb` | {'int': 3079} |
| `kind` | {'str': 3079} |
| `memAvailableKb` | {'int': 3079} |
| `memTotalKb` | {'int': 3079} |
| `otherPssKb` | {'int': 3079} |
| `processes` | {'int': 3079} |
| `pssFallbackProcesses` | {'int': 3079} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3079} |
| `boundedLogPssKb` | {'int': 3079} |
| `boxNodeOtherPssKb` | {'int': 3079} |
| `cookiePersistPssKb` | {'int': 3079} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3079} |
| `execDaemonWindowProcesses` | {'int': 3079} |
| `execDaemonWindowPssKb` | {'int': 3079} |
| `kind` | {'str': 3079} |
| `playwrightServerPssKb` | {'int': 3079} |
| `playwrightWorkerPssKb` | {'int': 3079} |
| `sandHostPssKb` | {'int': 3079} |
| `sessionSyncPssKb` | {'int': 3079} |
| `supervisorPssKb` | {'int': 3079} |
| `uaGovernorPssKb` | {'int': 3079} |
| `unrecognizedNodeProcesses` | {'int': 3079} |
| `unrecognizedNodePssKb` | {'int': 3079} |
| `webBotAuthPssKb` | {'int': 3079} |
| `windowRouterPssKb` | {'int': 3079} |
| `xfcePanelPssKb` | {'int': 3079} |
| `xvfbPssKb` | {'int': 3079} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 744} |
| `kind` | {'str': 744} |
| `source` | {'str': 744} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3079 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

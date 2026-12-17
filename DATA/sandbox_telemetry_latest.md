# sandbox_telemetry_parse — 2026-12-18 00:23:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5270318 lines=11439
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5138 |
| `process_role_sample` | 5138 |
| `store_fuse_start` | 1153 |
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
| `chromeBrowserPssKb` | {'int': 5138} |
| `chromeGpuPssKb` | {'int': 5138} |
| `chromeOtherPssKb` | {'int': 5138} |
| `chromeProcesses` | {'int': 5138} |
| `chromeProfiles` | {'int': 5138} |
| `chromeRendererMaxPssKb` | {'int': 5138} |
| `chromeRendererPssKb` | {'int': 5138} |
| `chromeRenderers` | {'int': 5138} |
| `chromeTabs` | {'int': 5138} |
| `chromeTabsProbedProfiles` | {'int': 5138} |
| `chromeUtilityPssKb` | {'int': 5138} |
| `desktopPssKb` | {'int': 5138} |
| `hostPssKb` | {'int': 5138} |
| `kind` | {'str': 5138} |
| `memAvailableKb` | {'int': 5138} |
| `memTotalKb` | {'int': 5138} |
| `otherPssKb` | {'int': 5138} |
| `processes` | {'int': 5138} |
| `pssFallbackProcesses` | {'int': 5138} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5138} |
| `boundedLogPssKb` | {'int': 5138} |
| `boxNodeOtherPssKb` | {'int': 5138} |
| `cookiePersistPssKb` | {'int': 5138} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5138} |
| `execDaemonWindowProcesses` | {'int': 5138} |
| `execDaemonWindowPssKb` | {'int': 5138} |
| `kind` | {'str': 5138} |
| `playwrightServerPssKb` | {'int': 5138} |
| `playwrightWorkerPssKb` | {'int': 5138} |
| `sandHostPssKb` | {'int': 5138} |
| `sessionSyncPssKb` | {'int': 5138} |
| `supervisorPssKb` | {'int': 5138} |
| `uaGovernorPssKb` | {'int': 5138} |
| `unrecognizedNodeProcesses` | {'int': 5138} |
| `unrecognizedNodePssKb` | {'int': 5138} |
| `webBotAuthPssKb` | {'int': 5138} |
| `windowRouterPssKb` | {'int': 5138} |
| `xfcePanelPssKb` | {'int': 5138} |
| `xvfbPssKb` | {'int': 5138} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1153} |
| `kind` | {'str': 1153} |
| `source` | {'str': 1153} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5138 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

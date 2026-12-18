# sandbox_telemetry_parse — 2026-12-18 08:54:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5642040 lines=12239
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5502 |
| `process_role_sample` | 5502 |
| `store_fuse_start` | 1225 |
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
| `chromeBrowserPssKb` | {'int': 5502} |
| `chromeGpuPssKb` | {'int': 5502} |
| `chromeOtherPssKb` | {'int': 5502} |
| `chromeProcesses` | {'int': 5502} |
| `chromeProfiles` | {'int': 5502} |
| `chromeRendererMaxPssKb` | {'int': 5502} |
| `chromeRendererPssKb` | {'int': 5502} |
| `chromeRenderers` | {'int': 5502} |
| `chromeTabs` | {'int': 5502} |
| `chromeTabsProbedProfiles` | {'int': 5502} |
| `chromeUtilityPssKb` | {'int': 5502} |
| `desktopPssKb` | {'int': 5502} |
| `hostPssKb` | {'int': 5502} |
| `kind` | {'str': 5502} |
| `memAvailableKb` | {'int': 5502} |
| `memTotalKb` | {'int': 5502} |
| `otherPssKb` | {'int': 5502} |
| `processes` | {'int': 5502} |
| `pssFallbackProcesses` | {'int': 5502} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5502} |
| `boundedLogPssKb` | {'int': 5502} |
| `boxNodeOtherPssKb` | {'int': 5502} |
| `cookiePersistPssKb` | {'int': 5502} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5502} |
| `execDaemonWindowProcesses` | {'int': 5502} |
| `execDaemonWindowPssKb` | {'int': 5502} |
| `kind` | {'str': 5502} |
| `playwrightServerPssKb` | {'int': 5502} |
| `playwrightWorkerPssKb` | {'int': 5502} |
| `sandHostPssKb` | {'int': 5502} |
| `sessionSyncPssKb` | {'int': 5502} |
| `supervisorPssKb` | {'int': 5502} |
| `uaGovernorPssKb` | {'int': 5502} |
| `unrecognizedNodeProcesses` | {'int': 5502} |
| `unrecognizedNodePssKb` | {'int': 5502} |
| `webBotAuthPssKb` | {'int': 5502} |
| `windowRouterPssKb` | {'int': 5502} |
| `xfcePanelPssKb` | {'int': 5502} |
| `xvfbPssKb` | {'int': 5502} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1225} |
| `kind` | {'str': 1225} |
| `source` | {'str': 1225} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5502 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

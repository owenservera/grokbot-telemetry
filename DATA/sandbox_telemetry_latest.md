# sandbox_telemetry_parse — 2026-12-16 20:08:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3973351 lines=8658
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3874 |
| `process_role_sample` | 3874 |
| `store_fuse_start` | 900 |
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
| `chromeBrowserPssKb` | {'int': 3874} |
| `chromeGpuPssKb` | {'int': 3874} |
| `chromeOtherPssKb` | {'int': 3874} |
| `chromeProcesses` | {'int': 3874} |
| `chromeProfiles` | {'int': 3874} |
| `chromeRendererMaxPssKb` | {'int': 3874} |
| `chromeRendererPssKb` | {'int': 3874} |
| `chromeRenderers` | {'int': 3874} |
| `chromeTabs` | {'int': 3874} |
| `chromeTabsProbedProfiles` | {'int': 3874} |
| `chromeUtilityPssKb` | {'int': 3874} |
| `desktopPssKb` | {'int': 3874} |
| `hostPssKb` | {'int': 3874} |
| `kind` | {'str': 3874} |
| `memAvailableKb` | {'int': 3874} |
| `memTotalKb` | {'int': 3874} |
| `otherPssKb` | {'int': 3874} |
| `processes` | {'int': 3874} |
| `pssFallbackProcesses` | {'int': 3874} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3874} |
| `boundedLogPssKb` | {'int': 3874} |
| `boxNodeOtherPssKb` | {'int': 3874} |
| `cookiePersistPssKb` | {'int': 3874} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3874} |
| `execDaemonWindowProcesses` | {'int': 3874} |
| `execDaemonWindowPssKb` | {'int': 3874} |
| `kind` | {'str': 3874} |
| `playwrightServerPssKb` | {'int': 3874} |
| `playwrightWorkerPssKb` | {'int': 3874} |
| `sandHostPssKb` | {'int': 3874} |
| `sessionSyncPssKb` | {'int': 3874} |
| `supervisorPssKb` | {'int': 3874} |
| `uaGovernorPssKb` | {'int': 3874} |
| `unrecognizedNodeProcesses` | {'int': 3874} |
| `unrecognizedNodePssKb` | {'int': 3874} |
| `webBotAuthPssKb` | {'int': 3874} |
| `windowRouterPssKb` | {'int': 3874} |
| `xfcePanelPssKb` | {'int': 3874} |
| `xvfbPssKb` | {'int': 3874} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 900} |
| `kind` | {'str': 900} |
| `source` | {'str': 900} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3874 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

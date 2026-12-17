# sandbox_telemetry_parse — 2026-12-17 20:21:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5091783 lines=11056
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4964 |
| `process_role_sample` | 4964 |
| `store_fuse_start` | 1118 |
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
| `chromeBrowserPssKb` | {'int': 4964} |
| `chromeGpuPssKb` | {'int': 4964} |
| `chromeOtherPssKb` | {'int': 4964} |
| `chromeProcesses` | {'int': 4964} |
| `chromeProfiles` | {'int': 4964} |
| `chromeRendererMaxPssKb` | {'int': 4964} |
| `chromeRendererPssKb` | {'int': 4964} |
| `chromeRenderers` | {'int': 4964} |
| `chromeTabs` | {'int': 4964} |
| `chromeTabsProbedProfiles` | {'int': 4964} |
| `chromeUtilityPssKb` | {'int': 4964} |
| `desktopPssKb` | {'int': 4964} |
| `hostPssKb` | {'int': 4964} |
| `kind` | {'str': 4964} |
| `memAvailableKb` | {'int': 4964} |
| `memTotalKb` | {'int': 4964} |
| `otherPssKb` | {'int': 4964} |
| `processes` | {'int': 4964} |
| `pssFallbackProcesses` | {'int': 4964} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4964} |
| `boundedLogPssKb` | {'int': 4964} |
| `boxNodeOtherPssKb` | {'int': 4964} |
| `cookiePersistPssKb` | {'int': 4964} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4964} |
| `execDaemonWindowProcesses` | {'int': 4964} |
| `execDaemonWindowPssKb` | {'int': 4964} |
| `kind` | {'str': 4964} |
| `playwrightServerPssKb` | {'int': 4964} |
| `playwrightWorkerPssKb` | {'int': 4964} |
| `sandHostPssKb` | {'int': 4964} |
| `sessionSyncPssKb` | {'int': 4964} |
| `supervisorPssKb` | {'int': 4964} |
| `uaGovernorPssKb` | {'int': 4964} |
| `unrecognizedNodeProcesses` | {'int': 4964} |
| `unrecognizedNodePssKb` | {'int': 4964} |
| `webBotAuthPssKb` | {'int': 4964} |
| `windowRouterPssKb` | {'int': 4964} |
| `xfcePanelPssKb` | {'int': 4964} |
| `xvfbPssKb` | {'int': 4964} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1118} |
| `kind` | {'str': 1118} |
| `source` | {'str': 1118} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4964 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

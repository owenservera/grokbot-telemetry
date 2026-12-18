# sandbox_telemetry_parse — 2026-12-18 18:46:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6049683 lines=13130
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5900 |
| `process_role_sample` | 5900 |
| `store_fuse_start` | 1320 |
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
| `chromeBrowserPssKb` | {'int': 5900} |
| `chromeGpuPssKb` | {'int': 5900} |
| `chromeOtherPssKb` | {'int': 5900} |
| `chromeProcesses` | {'int': 5900} |
| `chromeProfiles` | {'int': 5900} |
| `chromeRendererMaxPssKb` | {'int': 5900} |
| `chromeRendererPssKb` | {'int': 5900} |
| `chromeRenderers` | {'int': 5900} |
| `chromeTabs` | {'int': 5900} |
| `chromeTabsProbedProfiles` | {'int': 5900} |
| `chromeUtilityPssKb` | {'int': 5900} |
| `desktopPssKb` | {'int': 5900} |
| `hostPssKb` | {'int': 5900} |
| `kind` | {'str': 5900} |
| `memAvailableKb` | {'int': 5900} |
| `memTotalKb` | {'int': 5900} |
| `otherPssKb` | {'int': 5900} |
| `processes` | {'int': 5900} |
| `pssFallbackProcesses` | {'int': 5900} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5900} |
| `boundedLogPssKb` | {'int': 5900} |
| `boxNodeOtherPssKb` | {'int': 5900} |
| `cookiePersistPssKb` | {'int': 5900} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5900} |
| `execDaemonWindowProcesses` | {'int': 5900} |
| `execDaemonWindowPssKb` | {'int': 5900} |
| `kind` | {'str': 5900} |
| `playwrightServerPssKb` | {'int': 5900} |
| `playwrightWorkerPssKb` | {'int': 5900} |
| `sandHostPssKb` | {'int': 5900} |
| `sessionSyncPssKb` | {'int': 5900} |
| `supervisorPssKb` | {'int': 5900} |
| `uaGovernorPssKb` | {'int': 5900} |
| `unrecognizedNodeProcesses` | {'int': 5900} |
| `unrecognizedNodePssKb` | {'int': 5900} |
| `webBotAuthPssKb` | {'int': 5900} |
| `windowRouterPssKb` | {'int': 5900} |
| `xfcePanelPssKb` | {'int': 5900} |
| `xvfbPssKb` | {'int': 5900} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1320} |
| `kind` | {'str': 1320} |
| `source` | {'str': 1320} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5900 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

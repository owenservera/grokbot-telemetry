# sandbox_telemetry_parse — 2026-12-17 21:22:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5135968 lines=11152
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5007 |
| `process_role_sample` | 5007 |
| `store_fuse_start` | 1128 |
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
| `chromeBrowserPssKb` | {'int': 5007} |
| `chromeGpuPssKb` | {'int': 5007} |
| `chromeOtherPssKb` | {'int': 5007} |
| `chromeProcesses` | {'int': 5007} |
| `chromeProfiles` | {'int': 5007} |
| `chromeRendererMaxPssKb` | {'int': 5007} |
| `chromeRendererPssKb` | {'int': 5007} |
| `chromeRenderers` | {'int': 5007} |
| `chromeTabs` | {'int': 5007} |
| `chromeTabsProbedProfiles` | {'int': 5007} |
| `chromeUtilityPssKb` | {'int': 5007} |
| `desktopPssKb` | {'int': 5007} |
| `hostPssKb` | {'int': 5007} |
| `kind` | {'str': 5007} |
| `memAvailableKb` | {'int': 5007} |
| `memTotalKb` | {'int': 5007} |
| `otherPssKb` | {'int': 5007} |
| `processes` | {'int': 5007} |
| `pssFallbackProcesses` | {'int': 5007} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5007} |
| `boundedLogPssKb` | {'int': 5007} |
| `boxNodeOtherPssKb` | {'int': 5007} |
| `cookiePersistPssKb` | {'int': 5007} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5007} |
| `execDaemonWindowProcesses` | {'int': 5007} |
| `execDaemonWindowPssKb` | {'int': 5007} |
| `kind` | {'str': 5007} |
| `playwrightServerPssKb` | {'int': 5007} |
| `playwrightWorkerPssKb` | {'int': 5007} |
| `sandHostPssKb` | {'int': 5007} |
| `sessionSyncPssKb` | {'int': 5007} |
| `supervisorPssKb` | {'int': 5007} |
| `uaGovernorPssKb` | {'int': 5007} |
| `unrecognizedNodeProcesses` | {'int': 5007} |
| `unrecognizedNodePssKb` | {'int': 5007} |
| `webBotAuthPssKb` | {'int': 5007} |
| `windowRouterPssKb` | {'int': 5007} |
| `xfcePanelPssKb` | {'int': 5007} |
| `xvfbPssKb` | {'int': 5007} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1128} |
| `kind` | {'str': 1128} |
| `source` | {'str': 1128} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5007 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

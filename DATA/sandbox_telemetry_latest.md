# sandbox_telemetry_parse — 2026-12-22 19:57:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7856928 lines=17044
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7665 |
| `process_role_sample` | 7665 |
| `store_fuse_start` | 1702 |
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
| `chromeBrowserPssKb` | {'int': 7665} |
| `chromeGpuPssKb` | {'int': 7665} |
| `chromeOtherPssKb` | {'int': 7665} |
| `chromeProcesses` | {'int': 7665} |
| `chromeProfiles` | {'int': 7665} |
| `chromeRendererMaxPssKb` | {'int': 7665} |
| `chromeRendererPssKb` | {'int': 7665} |
| `chromeRenderers` | {'int': 7665} |
| `chromeTabs` | {'int': 7665} |
| `chromeTabsProbedProfiles` | {'int': 7665} |
| `chromeUtilityPssKb` | {'int': 7665} |
| `desktopPssKb` | {'int': 7665} |
| `hostPssKb` | {'int': 7665} |
| `kind` | {'str': 7665} |
| `memAvailableKb` | {'int': 7665} |
| `memTotalKb` | {'int': 7665} |
| `otherPssKb` | {'int': 7665} |
| `processes` | {'int': 7665} |
| `pssFallbackProcesses` | {'int': 7665} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7665} |
| `boundedLogPssKb` | {'int': 7665} |
| `boxNodeOtherPssKb` | {'int': 7665} |
| `cookiePersistPssKb` | {'int': 7665} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7665} |
| `execDaemonWindowProcesses` | {'int': 7665} |
| `execDaemonWindowPssKb` | {'int': 7665} |
| `kind` | {'str': 7665} |
| `playwrightServerPssKb` | {'int': 7665} |
| `playwrightWorkerPssKb` | {'int': 7665} |
| `sandHostPssKb` | {'int': 7665} |
| `sessionSyncPssKb` | {'int': 7665} |
| `supervisorPssKb` | {'int': 7665} |
| `uaGovernorPssKb` | {'int': 7665} |
| `unrecognizedNodeProcesses` | {'int': 7665} |
| `unrecognizedNodePssKb` | {'int': 7665} |
| `webBotAuthPssKb` | {'int': 7665} |
| `windowRouterPssKb` | {'int': 7665} |
| `xfcePanelPssKb` | {'int': 7665} |
| `xvfbPssKb` | {'int': 7665} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1702} |
| `kind` | {'str': 1702} |
| `source` | {'str': 1702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7665 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

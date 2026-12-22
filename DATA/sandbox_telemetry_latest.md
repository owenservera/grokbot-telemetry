# sandbox_telemetry_parse — 2026-12-22 16:06:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7704487 lines=16711
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7517 |
| `process_role_sample` | 7517 |
| `store_fuse_start` | 1665 |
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
| `chromeBrowserPssKb` | {'int': 7517} |
| `chromeGpuPssKb` | {'int': 7517} |
| `chromeOtherPssKb` | {'int': 7517} |
| `chromeProcesses` | {'int': 7517} |
| `chromeProfiles` | {'int': 7517} |
| `chromeRendererMaxPssKb` | {'int': 7517} |
| `chromeRendererPssKb` | {'int': 7517} |
| `chromeRenderers` | {'int': 7517} |
| `chromeTabs` | {'int': 7517} |
| `chromeTabsProbedProfiles` | {'int': 7517} |
| `chromeUtilityPssKb` | {'int': 7517} |
| `desktopPssKb` | {'int': 7517} |
| `hostPssKb` | {'int': 7517} |
| `kind` | {'str': 7517} |
| `memAvailableKb` | {'int': 7517} |
| `memTotalKb` | {'int': 7517} |
| `otherPssKb` | {'int': 7517} |
| `processes` | {'int': 7517} |
| `pssFallbackProcesses` | {'int': 7517} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7517} |
| `boundedLogPssKb` | {'int': 7517} |
| `boxNodeOtherPssKb` | {'int': 7517} |
| `cookiePersistPssKb` | {'int': 7517} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7517} |
| `execDaemonWindowProcesses` | {'int': 7517} |
| `execDaemonWindowPssKb` | {'int': 7517} |
| `kind` | {'str': 7517} |
| `playwrightServerPssKb` | {'int': 7517} |
| `playwrightWorkerPssKb` | {'int': 7517} |
| `sandHostPssKb` | {'int': 7517} |
| `sessionSyncPssKb` | {'int': 7517} |
| `supervisorPssKb` | {'int': 7517} |
| `uaGovernorPssKb` | {'int': 7517} |
| `unrecognizedNodeProcesses` | {'int': 7517} |
| `unrecognizedNodePssKb` | {'int': 7517} |
| `webBotAuthPssKb` | {'int': 7517} |
| `windowRouterPssKb` | {'int': 7517} |
| `xfcePanelPssKb` | {'int': 7517} |
| `xvfbPssKb` | {'int': 7517} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1665} |
| `kind` | {'str': 1665} |
| `source` | {'str': 1665} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7517 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

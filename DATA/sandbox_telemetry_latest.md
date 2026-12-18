# sandbox_telemetry_parse — 2026-12-18 17:37:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5999299 lines=13019
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5851 |
| `process_role_sample` | 5851 |
| `store_fuse_start` | 1307 |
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
| `chromeBrowserPssKb` | {'int': 5851} |
| `chromeGpuPssKb` | {'int': 5851} |
| `chromeOtherPssKb` | {'int': 5851} |
| `chromeProcesses` | {'int': 5851} |
| `chromeProfiles` | {'int': 5851} |
| `chromeRendererMaxPssKb` | {'int': 5851} |
| `chromeRendererPssKb` | {'int': 5851} |
| `chromeRenderers` | {'int': 5851} |
| `chromeTabs` | {'int': 5851} |
| `chromeTabsProbedProfiles` | {'int': 5851} |
| `chromeUtilityPssKb` | {'int': 5851} |
| `desktopPssKb` | {'int': 5851} |
| `hostPssKb` | {'int': 5851} |
| `kind` | {'str': 5851} |
| `memAvailableKb` | {'int': 5851} |
| `memTotalKb` | {'int': 5851} |
| `otherPssKb` | {'int': 5851} |
| `processes` | {'int': 5851} |
| `pssFallbackProcesses` | {'int': 5851} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5851} |
| `boundedLogPssKb` | {'int': 5851} |
| `boxNodeOtherPssKb` | {'int': 5851} |
| `cookiePersistPssKb` | {'int': 5851} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5851} |
| `execDaemonWindowProcesses` | {'int': 5851} |
| `execDaemonWindowPssKb` | {'int': 5851} |
| `kind` | {'str': 5851} |
| `playwrightServerPssKb` | {'int': 5851} |
| `playwrightWorkerPssKb` | {'int': 5851} |
| `sandHostPssKb` | {'int': 5851} |
| `sessionSyncPssKb` | {'int': 5851} |
| `supervisorPssKb` | {'int': 5851} |
| `uaGovernorPssKb` | {'int': 5851} |
| `unrecognizedNodeProcesses` | {'int': 5851} |
| `unrecognizedNodePssKb` | {'int': 5851} |
| `webBotAuthPssKb` | {'int': 5851} |
| `windowRouterPssKb` | {'int': 5851} |
| `xfcePanelPssKb` | {'int': 5851} |
| `xvfbPssKb` | {'int': 5851} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1307} |
| `kind` | {'str': 1307} |
| `source` | {'str': 1307} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5851 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

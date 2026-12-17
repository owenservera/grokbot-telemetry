# sandbox_telemetry_parse — 2026-12-17 17:53:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4983701 lines=10819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4859 |
| `process_role_sample` | 4859 |
| `store_fuse_start` | 1091 |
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
| `chromeBrowserPssKb` | {'int': 4859} |
| `chromeGpuPssKb` | {'int': 4859} |
| `chromeOtherPssKb` | {'int': 4859} |
| `chromeProcesses` | {'int': 4859} |
| `chromeProfiles` | {'int': 4859} |
| `chromeRendererMaxPssKb` | {'int': 4859} |
| `chromeRendererPssKb` | {'int': 4859} |
| `chromeRenderers` | {'int': 4859} |
| `chromeTabs` | {'int': 4859} |
| `chromeTabsProbedProfiles` | {'int': 4859} |
| `chromeUtilityPssKb` | {'int': 4859} |
| `desktopPssKb` | {'int': 4859} |
| `hostPssKb` | {'int': 4859} |
| `kind` | {'str': 4859} |
| `memAvailableKb` | {'int': 4859} |
| `memTotalKb` | {'int': 4859} |
| `otherPssKb` | {'int': 4859} |
| `processes` | {'int': 4859} |
| `pssFallbackProcesses` | {'int': 4859} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4859} |
| `boundedLogPssKb` | {'int': 4859} |
| `boxNodeOtherPssKb` | {'int': 4859} |
| `cookiePersistPssKb` | {'int': 4859} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4859} |
| `execDaemonWindowProcesses` | {'int': 4859} |
| `execDaemonWindowPssKb` | {'int': 4859} |
| `kind` | {'str': 4859} |
| `playwrightServerPssKb` | {'int': 4859} |
| `playwrightWorkerPssKb` | {'int': 4859} |
| `sandHostPssKb` | {'int': 4859} |
| `sessionSyncPssKb` | {'int': 4859} |
| `supervisorPssKb` | {'int': 4859} |
| `uaGovernorPssKb` | {'int': 4859} |
| `unrecognizedNodeProcesses` | {'int': 4859} |
| `unrecognizedNodePssKb` | {'int': 4859} |
| `webBotAuthPssKb` | {'int': 4859} |
| `windowRouterPssKb` | {'int': 4859} |
| `xfcePanelPssKb` | {'int': 4859} |
| `xvfbPssKb` | {'int': 4859} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1091} |
| `kind` | {'str': 1091} |
| `source` | {'str': 1091} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4859 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

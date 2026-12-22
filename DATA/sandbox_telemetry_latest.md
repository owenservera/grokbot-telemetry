# sandbox_telemetry_parse — 2026-12-22 02:28:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7143887 lines=15492
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6971 |
| `process_role_sample` | 6971 |
| `store_fuse_start` | 1538 |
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
| `chromeBrowserPssKb` | {'int': 6971} |
| `chromeGpuPssKb` | {'int': 6971} |
| `chromeOtherPssKb` | {'int': 6971} |
| `chromeProcesses` | {'int': 6971} |
| `chromeProfiles` | {'int': 6971} |
| `chromeRendererMaxPssKb` | {'int': 6971} |
| `chromeRendererPssKb` | {'int': 6971} |
| `chromeRenderers` | {'int': 6971} |
| `chromeTabs` | {'int': 6971} |
| `chromeTabsProbedProfiles` | {'int': 6971} |
| `chromeUtilityPssKb` | {'int': 6971} |
| `desktopPssKb` | {'int': 6971} |
| `hostPssKb` | {'int': 6971} |
| `kind` | {'str': 6971} |
| `memAvailableKb` | {'int': 6971} |
| `memTotalKb` | {'int': 6971} |
| `otherPssKb` | {'int': 6971} |
| `processes` | {'int': 6971} |
| `pssFallbackProcesses` | {'int': 6971} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6971} |
| `boundedLogPssKb` | {'int': 6971} |
| `boxNodeOtherPssKb` | {'int': 6971} |
| `cookiePersistPssKb` | {'int': 6971} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6971} |
| `execDaemonWindowProcesses` | {'int': 6971} |
| `execDaemonWindowPssKb` | {'int': 6971} |
| `kind` | {'str': 6971} |
| `playwrightServerPssKb` | {'int': 6971} |
| `playwrightWorkerPssKb` | {'int': 6971} |
| `sandHostPssKb` | {'int': 6971} |
| `sessionSyncPssKb` | {'int': 6971} |
| `supervisorPssKb` | {'int': 6971} |
| `uaGovernorPssKb` | {'int': 6971} |
| `unrecognizedNodeProcesses` | {'int': 6971} |
| `unrecognizedNodePssKb` | {'int': 6971} |
| `webBotAuthPssKb` | {'int': 6971} |
| `windowRouterPssKb` | {'int': 6971} |
| `xfcePanelPssKb` | {'int': 6971} |
| `xvfbPssKb` | {'int': 6971} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1538} |
| `kind` | {'str': 1538} |
| `source` | {'str': 1538} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6971 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

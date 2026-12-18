# sandbox_telemetry_parse — 2026-12-18 13:23:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5834237 lines=12655
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5690 |
| `process_role_sample` | 5690 |
| `store_fuse_start` | 1265 |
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
| `chromeBrowserPssKb` | {'int': 5690} |
| `chromeGpuPssKb` | {'int': 5690} |
| `chromeOtherPssKb` | {'int': 5690} |
| `chromeProcesses` | {'int': 5690} |
| `chromeProfiles` | {'int': 5690} |
| `chromeRendererMaxPssKb` | {'int': 5690} |
| `chromeRendererPssKb` | {'int': 5690} |
| `chromeRenderers` | {'int': 5690} |
| `chromeTabs` | {'int': 5690} |
| `chromeTabsProbedProfiles` | {'int': 5690} |
| `chromeUtilityPssKb` | {'int': 5690} |
| `desktopPssKb` | {'int': 5690} |
| `hostPssKb` | {'int': 5690} |
| `kind` | {'str': 5690} |
| `memAvailableKb` | {'int': 5690} |
| `memTotalKb` | {'int': 5690} |
| `otherPssKb` | {'int': 5690} |
| `processes` | {'int': 5690} |
| `pssFallbackProcesses` | {'int': 5690} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5690} |
| `boundedLogPssKb` | {'int': 5690} |
| `boxNodeOtherPssKb` | {'int': 5690} |
| `cookiePersistPssKb` | {'int': 5690} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5690} |
| `execDaemonWindowProcesses` | {'int': 5690} |
| `execDaemonWindowPssKb` | {'int': 5690} |
| `kind` | {'str': 5690} |
| `playwrightServerPssKb` | {'int': 5690} |
| `playwrightWorkerPssKb` | {'int': 5690} |
| `sandHostPssKb` | {'int': 5690} |
| `sessionSyncPssKb` | {'int': 5690} |
| `supervisorPssKb` | {'int': 5690} |
| `uaGovernorPssKb` | {'int': 5690} |
| `unrecognizedNodeProcesses` | {'int': 5690} |
| `unrecognizedNodePssKb` | {'int': 5690} |
| `webBotAuthPssKb` | {'int': 5690} |
| `windowRouterPssKb` | {'int': 5690} |
| `xfcePanelPssKb` | {'int': 5690} |
| `xvfbPssKb` | {'int': 5690} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1265} |
| `kind` | {'str': 1265} |
| `source` | {'str': 1265} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5690 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

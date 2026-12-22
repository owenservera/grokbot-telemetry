# sandbox_telemetry_parse — 2026-12-22 02:23:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7140796 lines=15485
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6968 |
| `process_role_sample` | 6968 |
| `store_fuse_start` | 1537 |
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
| `chromeBrowserPssKb` | {'int': 6968} |
| `chromeGpuPssKb` | {'int': 6968} |
| `chromeOtherPssKb` | {'int': 6968} |
| `chromeProcesses` | {'int': 6968} |
| `chromeProfiles` | {'int': 6968} |
| `chromeRendererMaxPssKb` | {'int': 6968} |
| `chromeRendererPssKb` | {'int': 6968} |
| `chromeRenderers` | {'int': 6968} |
| `chromeTabs` | {'int': 6968} |
| `chromeTabsProbedProfiles` | {'int': 6968} |
| `chromeUtilityPssKb` | {'int': 6968} |
| `desktopPssKb` | {'int': 6968} |
| `hostPssKb` | {'int': 6968} |
| `kind` | {'str': 6968} |
| `memAvailableKb` | {'int': 6968} |
| `memTotalKb` | {'int': 6968} |
| `otherPssKb` | {'int': 6968} |
| `processes` | {'int': 6968} |
| `pssFallbackProcesses` | {'int': 6968} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6968} |
| `boundedLogPssKb` | {'int': 6968} |
| `boxNodeOtherPssKb` | {'int': 6968} |
| `cookiePersistPssKb` | {'int': 6968} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6968} |
| `execDaemonWindowProcesses` | {'int': 6968} |
| `execDaemonWindowPssKb` | {'int': 6968} |
| `kind` | {'str': 6968} |
| `playwrightServerPssKb` | {'int': 6968} |
| `playwrightWorkerPssKb` | {'int': 6968} |
| `sandHostPssKb` | {'int': 6968} |
| `sessionSyncPssKb` | {'int': 6968} |
| `supervisorPssKb` | {'int': 6968} |
| `uaGovernorPssKb` | {'int': 6968} |
| `unrecognizedNodeProcesses` | {'int': 6968} |
| `unrecognizedNodePssKb` | {'int': 6968} |
| `webBotAuthPssKb` | {'int': 6968} |
| `windowRouterPssKb` | {'int': 6968} |
| `xfcePanelPssKb` | {'int': 6968} |
| `xvfbPssKb` | {'int': 6968} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1537} |
| `kind` | {'str': 1537} |
| `source` | {'str': 1537} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6968 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

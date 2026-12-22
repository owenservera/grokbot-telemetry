# sandbox_telemetry_parse — 2026-12-22 06:13:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7308275 lines=15847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7132 |
| `process_role_sample` | 7132 |
| `store_fuse_start` | 1571 |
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
| `chromeBrowserPssKb` | {'int': 7132} |
| `chromeGpuPssKb` | {'int': 7132} |
| `chromeOtherPssKb` | {'int': 7132} |
| `chromeProcesses` | {'int': 7132} |
| `chromeProfiles` | {'int': 7132} |
| `chromeRendererMaxPssKb` | {'int': 7132} |
| `chromeRendererPssKb` | {'int': 7132} |
| `chromeRenderers` | {'int': 7132} |
| `chromeTabs` | {'int': 7132} |
| `chromeTabsProbedProfiles` | {'int': 7132} |
| `chromeUtilityPssKb` | {'int': 7132} |
| `desktopPssKb` | {'int': 7132} |
| `hostPssKb` | {'int': 7132} |
| `kind` | {'str': 7132} |
| `memAvailableKb` | {'int': 7132} |
| `memTotalKb` | {'int': 7132} |
| `otherPssKb` | {'int': 7132} |
| `processes` | {'int': 7132} |
| `pssFallbackProcesses` | {'int': 7132} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7132} |
| `boundedLogPssKb` | {'int': 7132} |
| `boxNodeOtherPssKb` | {'int': 7132} |
| `cookiePersistPssKb` | {'int': 7132} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7132} |
| `execDaemonWindowProcesses` | {'int': 7132} |
| `execDaemonWindowPssKb` | {'int': 7132} |
| `kind` | {'str': 7132} |
| `playwrightServerPssKb` | {'int': 7132} |
| `playwrightWorkerPssKb` | {'int': 7132} |
| `sandHostPssKb` | {'int': 7132} |
| `sessionSyncPssKb` | {'int': 7132} |
| `supervisorPssKb` | {'int': 7132} |
| `uaGovernorPssKb` | {'int': 7132} |
| `unrecognizedNodeProcesses` | {'int': 7132} |
| `unrecognizedNodePssKb` | {'int': 7132} |
| `webBotAuthPssKb` | {'int': 7132} |
| `windowRouterPssKb` | {'int': 7132} |
| `xfcePanelPssKb` | {'int': 7132} |
| `xvfbPssKb` | {'int': 7132} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1571} |
| `kind` | {'str': 1571} |
| `source` | {'str': 1571} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7132 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-14 21:23:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1934083 lines=4264
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1888 |
| `process_role_sample` | 1888 |
| `store_fuse_start` | 480 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1888} |
| `chromeGpuPssKb` | {'int': 1888} |
| `chromeOtherPssKb` | {'int': 1888} |
| `chromeProcesses` | {'int': 1888} |
| `chromeProfiles` | {'int': 1888} |
| `chromeRendererMaxPssKb` | {'int': 1888} |
| `chromeRendererPssKb` | {'int': 1888} |
| `chromeRenderers` | {'int': 1888} |
| `chromeTabs` | {'int': 1888} |
| `chromeTabsProbedProfiles` | {'int': 1888} |
| `chromeUtilityPssKb` | {'int': 1888} |
| `desktopPssKb` | {'int': 1888} |
| `hostPssKb` | {'int': 1888} |
| `kind` | {'str': 1888} |
| `memAvailableKb` | {'int': 1888} |
| `memTotalKb` | {'int': 1888} |
| `otherPssKb` | {'int': 1888} |
| `processes` | {'int': 1888} |
| `pssFallbackProcesses` | {'int': 1888} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1888} |
| `boundedLogPssKb` | {'int': 1888} |
| `boxNodeOtherPssKb` | {'int': 1888} |
| `cookiePersistPssKb` | {'int': 1888} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1888} |
| `execDaemonWindowProcesses` | {'int': 1888} |
| `execDaemonWindowPssKb` | {'int': 1888} |
| `kind` | {'str': 1888} |
| `playwrightServerPssKb` | {'int': 1888} |
| `playwrightWorkerPssKb` | {'int': 1888} |
| `sandHostPssKb` | {'int': 1888} |
| `sessionSyncPssKb` | {'int': 1888} |
| `supervisorPssKb` | {'int': 1888} |
| `uaGovernorPssKb` | {'int': 1888} |
| `unrecognizedNodeProcesses` | {'int': 1888} |
| `unrecognizedNodePssKb` | {'int': 1888} |
| `webBotAuthPssKb` | {'int': 1888} |
| `windowRouterPssKb` | {'int': 1888} |
| `xfcePanelPssKb` | {'int': 1888} |
| `xvfbPssKb` | {'int': 1888} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 480} |
| `kind` | {'str': 480} |
| `source` | {'str': 480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1888 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

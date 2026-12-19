# sandbox_telemetry_parse — 2026-12-19 05:03:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6484856 lines=14072
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6326 |
| `process_role_sample` | 6326 |
| `store_fuse_start` | 1410 |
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
| `chromeBrowserPssKb` | {'int': 6326} |
| `chromeGpuPssKb` | {'int': 6326} |
| `chromeOtherPssKb` | {'int': 6326} |
| `chromeProcesses` | {'int': 6326} |
| `chromeProfiles` | {'int': 6326} |
| `chromeRendererMaxPssKb` | {'int': 6326} |
| `chromeRendererPssKb` | {'int': 6326} |
| `chromeRenderers` | {'int': 6326} |
| `chromeTabs` | {'int': 6326} |
| `chromeTabsProbedProfiles` | {'int': 6326} |
| `chromeUtilityPssKb` | {'int': 6326} |
| `desktopPssKb` | {'int': 6326} |
| `hostPssKb` | {'int': 6326} |
| `kind` | {'str': 6326} |
| `memAvailableKb` | {'int': 6326} |
| `memTotalKb` | {'int': 6326} |
| `otherPssKb` | {'int': 6326} |
| `processes` | {'int': 6326} |
| `pssFallbackProcesses` | {'int': 6326} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6326} |
| `boundedLogPssKb` | {'int': 6326} |
| `boxNodeOtherPssKb` | {'int': 6326} |
| `cookiePersistPssKb` | {'int': 6326} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6326} |
| `execDaemonWindowProcesses` | {'int': 6326} |
| `execDaemonWindowPssKb` | {'int': 6326} |
| `kind` | {'str': 6326} |
| `playwrightServerPssKb` | {'int': 6326} |
| `playwrightWorkerPssKb` | {'int': 6326} |
| `sandHostPssKb` | {'int': 6326} |
| `sessionSyncPssKb` | {'int': 6326} |
| `supervisorPssKb` | {'int': 6326} |
| `uaGovernorPssKb` | {'int': 6326} |
| `unrecognizedNodeProcesses` | {'int': 6326} |
| `unrecognizedNodePssKb` | {'int': 6326} |
| `webBotAuthPssKb` | {'int': 6326} |
| `windowRouterPssKb` | {'int': 6326} |
| `xfcePanelPssKb` | {'int': 6326} |
| `xvfbPssKb` | {'int': 6326} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1410} |
| `kind` | {'str': 1410} |
| `source` | {'str': 1410} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6326 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

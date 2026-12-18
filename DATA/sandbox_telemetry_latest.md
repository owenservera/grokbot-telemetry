# sandbox_telemetry_parse — 2026-12-18 04:19:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5441916 lines=11807
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5306 |
| `process_role_sample` | 5306 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5306} |
| `chromeGpuPssKb` | {'int': 5306} |
| `chromeOtherPssKb` | {'int': 5306} |
| `chromeProcesses` | {'int': 5306} |
| `chromeProfiles` | {'int': 5306} |
| `chromeRendererMaxPssKb` | {'int': 5306} |
| `chromeRendererPssKb` | {'int': 5306} |
| `chromeRenderers` | {'int': 5306} |
| `chromeTabs` | {'int': 5306} |
| `chromeTabsProbedProfiles` | {'int': 5306} |
| `chromeUtilityPssKb` | {'int': 5306} |
| `desktopPssKb` | {'int': 5306} |
| `hostPssKb` | {'int': 5306} |
| `kind` | {'str': 5306} |
| `memAvailableKb` | {'int': 5306} |
| `memTotalKb` | {'int': 5306} |
| `otherPssKb` | {'int': 5306} |
| `processes` | {'int': 5306} |
| `pssFallbackProcesses` | {'int': 5306} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5306} |
| `boundedLogPssKb` | {'int': 5306} |
| `boxNodeOtherPssKb` | {'int': 5306} |
| `cookiePersistPssKb` | {'int': 5306} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5306} |
| `execDaemonWindowProcesses` | {'int': 5306} |
| `execDaemonWindowPssKb` | {'int': 5306} |
| `kind` | {'str': 5306} |
| `playwrightServerPssKb` | {'int': 5306} |
| `playwrightWorkerPssKb` | {'int': 5306} |
| `sandHostPssKb` | {'int': 5306} |
| `sessionSyncPssKb` | {'int': 5306} |
| `supervisorPssKb` | {'int': 5306} |
| `uaGovernorPssKb` | {'int': 5306} |
| `unrecognizedNodeProcesses` | {'int': 5306} |
| `unrecognizedNodePssKb` | {'int': 5306} |
| `webBotAuthPssKb` | {'int': 5306} |
| `windowRouterPssKb` | {'int': 5306} |
| `xfcePanelPssKb` | {'int': 5306} |
| `xvfbPssKb` | {'int': 5306} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5306 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

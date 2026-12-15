# sandbox_telemetry_parse — 2026-12-15 01:08:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2098899 lines=4615
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2049 |
| `process_role_sample` | 2049 |
| `store_fuse_start` | 509 |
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
| `chromeBrowserPssKb` | {'int': 2049} |
| `chromeGpuPssKb` | {'int': 2049} |
| `chromeOtherPssKb` | {'int': 2049} |
| `chromeProcesses` | {'int': 2049} |
| `chromeProfiles` | {'int': 2049} |
| `chromeRendererMaxPssKb` | {'int': 2049} |
| `chromeRendererPssKb` | {'int': 2049} |
| `chromeRenderers` | {'int': 2049} |
| `chromeTabs` | {'int': 2049} |
| `chromeTabsProbedProfiles` | {'int': 2049} |
| `chromeUtilityPssKb` | {'int': 2049} |
| `desktopPssKb` | {'int': 2049} |
| `hostPssKb` | {'int': 2049} |
| `kind` | {'str': 2049} |
| `memAvailableKb` | {'int': 2049} |
| `memTotalKb` | {'int': 2049} |
| `otherPssKb` | {'int': 2049} |
| `processes` | {'int': 2049} |
| `pssFallbackProcesses` | {'int': 2049} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2049} |
| `boundedLogPssKb` | {'int': 2049} |
| `boxNodeOtherPssKb` | {'int': 2049} |
| `cookiePersistPssKb` | {'int': 2049} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2049} |
| `execDaemonWindowProcesses` | {'int': 2049} |
| `execDaemonWindowPssKb` | {'int': 2049} |
| `kind` | {'str': 2049} |
| `playwrightServerPssKb` | {'int': 2049} |
| `playwrightWorkerPssKb` | {'int': 2049} |
| `sandHostPssKb` | {'int': 2049} |
| `sessionSyncPssKb` | {'int': 2049} |
| `supervisorPssKb` | {'int': 2049} |
| `uaGovernorPssKb` | {'int': 2049} |
| `unrecognizedNodeProcesses` | {'int': 2049} |
| `unrecognizedNodePssKb` | {'int': 2049} |
| `webBotAuthPssKb` | {'int': 2049} |
| `windowRouterPssKb` | {'int': 2049} |
| `xfcePanelPssKb` | {'int': 2049} |
| `xvfbPssKb` | {'int': 2049} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 509} |
| `kind` | {'str': 509} |
| `source` | {'str': 509} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2049 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

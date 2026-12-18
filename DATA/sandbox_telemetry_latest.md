# sandbox_telemetry_parse — 2026-12-18 15:53:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5928419 lines=12861
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5782 |
| `process_role_sample` | 5782 |
| `store_fuse_start` | 1287 |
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
| `chromeBrowserPssKb` | {'int': 5782} |
| `chromeGpuPssKb` | {'int': 5782} |
| `chromeOtherPssKb` | {'int': 5782} |
| `chromeProcesses` | {'int': 5782} |
| `chromeProfiles` | {'int': 5782} |
| `chromeRendererMaxPssKb` | {'int': 5782} |
| `chromeRendererPssKb` | {'int': 5782} |
| `chromeRenderers` | {'int': 5782} |
| `chromeTabs` | {'int': 5782} |
| `chromeTabsProbedProfiles` | {'int': 5782} |
| `chromeUtilityPssKb` | {'int': 5782} |
| `desktopPssKb` | {'int': 5782} |
| `hostPssKb` | {'int': 5782} |
| `kind` | {'str': 5782} |
| `memAvailableKb` | {'int': 5782} |
| `memTotalKb` | {'int': 5782} |
| `otherPssKb` | {'int': 5782} |
| `processes` | {'int': 5782} |
| `pssFallbackProcesses` | {'int': 5782} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5782} |
| `boundedLogPssKb` | {'int': 5782} |
| `boxNodeOtherPssKb` | {'int': 5782} |
| `cookiePersistPssKb` | {'int': 5782} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5782} |
| `execDaemonWindowProcesses` | {'int': 5782} |
| `execDaemonWindowPssKb` | {'int': 5782} |
| `kind` | {'str': 5782} |
| `playwrightServerPssKb` | {'int': 5782} |
| `playwrightWorkerPssKb` | {'int': 5782} |
| `sandHostPssKb` | {'int': 5782} |
| `sessionSyncPssKb` | {'int': 5782} |
| `supervisorPssKb` | {'int': 5782} |
| `uaGovernorPssKb` | {'int': 5782} |
| `unrecognizedNodeProcesses` | {'int': 5782} |
| `unrecognizedNodePssKb` | {'int': 5782} |
| `webBotAuthPssKb` | {'int': 5782} |
| `windowRouterPssKb` | {'int': 5782} |
| `xfcePanelPssKb` | {'int': 5782} |
| `xvfbPssKb` | {'int': 5782} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1287} |
| `kind` | {'str': 1287} |
| `source` | {'str': 1287} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5782 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

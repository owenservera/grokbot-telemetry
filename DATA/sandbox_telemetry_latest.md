# sandbox_telemetry_parse — 2026-12-23 07:02:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8328221 lines=18057
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8124 |
| `process_role_sample` | 8124 |
| `store_fuse_start` | 1797 |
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
| `chromeBrowserPssKb` | {'int': 8124} |
| `chromeGpuPssKb` | {'int': 8124} |
| `chromeOtherPssKb` | {'int': 8124} |
| `chromeProcesses` | {'int': 8124} |
| `chromeProfiles` | {'int': 8124} |
| `chromeRendererMaxPssKb` | {'int': 8124} |
| `chromeRendererPssKb` | {'int': 8124} |
| `chromeRenderers` | {'int': 8124} |
| `chromeTabs` | {'int': 8124} |
| `chromeTabsProbedProfiles` | {'int': 8124} |
| `chromeUtilityPssKb` | {'int': 8124} |
| `desktopPssKb` | {'int': 8124} |
| `hostPssKb` | {'int': 8124} |
| `kind` | {'str': 8124} |
| `memAvailableKb` | {'int': 8124} |
| `memTotalKb` | {'int': 8124} |
| `otherPssKb` | {'int': 8124} |
| `processes` | {'int': 8124} |
| `pssFallbackProcesses` | {'int': 8124} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8124} |
| `boundedLogPssKb` | {'int': 8124} |
| `boxNodeOtherPssKb` | {'int': 8124} |
| `cookiePersistPssKb` | {'int': 8124} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8124} |
| `execDaemonWindowProcesses` | {'int': 8124} |
| `execDaemonWindowPssKb` | {'int': 8124} |
| `kind` | {'str': 8124} |
| `playwrightServerPssKb` | {'int': 8124} |
| `playwrightWorkerPssKb` | {'int': 8124} |
| `sandHostPssKb` | {'int': 8124} |
| `sessionSyncPssKb` | {'int': 8124} |
| `supervisorPssKb` | {'int': 8124} |
| `uaGovernorPssKb` | {'int': 8124} |
| `unrecognizedNodeProcesses` | {'int': 8124} |
| `unrecognizedNodePssKb` | {'int': 8124} |
| `webBotAuthPssKb` | {'int': 8124} |
| `windowRouterPssKb` | {'int': 8124} |
| `xfcePanelPssKb` | {'int': 8124} |
| `xvfbPssKb` | {'int': 8124} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1797} |
| `kind` | {'str': 1797} |
| `source` | {'str': 1797} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8124 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

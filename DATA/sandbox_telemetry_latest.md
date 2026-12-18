# sandbox_telemetry_parse — 2026-12-18 06:37:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5540977 lines=12021
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5403 |
| `process_role_sample` | 5403 |
| `store_fuse_start` | 1205 |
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
| `chromeBrowserPssKb` | {'int': 5403} |
| `chromeGpuPssKb` | {'int': 5403} |
| `chromeOtherPssKb` | {'int': 5403} |
| `chromeProcesses` | {'int': 5403} |
| `chromeProfiles` | {'int': 5403} |
| `chromeRendererMaxPssKb` | {'int': 5403} |
| `chromeRendererPssKb` | {'int': 5403} |
| `chromeRenderers` | {'int': 5403} |
| `chromeTabs` | {'int': 5403} |
| `chromeTabsProbedProfiles` | {'int': 5403} |
| `chromeUtilityPssKb` | {'int': 5403} |
| `desktopPssKb` | {'int': 5403} |
| `hostPssKb` | {'int': 5403} |
| `kind` | {'str': 5403} |
| `memAvailableKb` | {'int': 5403} |
| `memTotalKb` | {'int': 5403} |
| `otherPssKb` | {'int': 5403} |
| `processes` | {'int': 5403} |
| `pssFallbackProcesses` | {'int': 5403} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5403} |
| `boundedLogPssKb` | {'int': 5403} |
| `boxNodeOtherPssKb` | {'int': 5403} |
| `cookiePersistPssKb` | {'int': 5403} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5403} |
| `execDaemonWindowProcesses` | {'int': 5403} |
| `execDaemonWindowPssKb` | {'int': 5403} |
| `kind` | {'str': 5403} |
| `playwrightServerPssKb` | {'int': 5403} |
| `playwrightWorkerPssKb` | {'int': 5403} |
| `sandHostPssKb` | {'int': 5403} |
| `sessionSyncPssKb` | {'int': 5403} |
| `supervisorPssKb` | {'int': 5403} |
| `uaGovernorPssKb` | {'int': 5403} |
| `unrecognizedNodeProcesses` | {'int': 5403} |
| `unrecognizedNodePssKb` | {'int': 5403} |
| `webBotAuthPssKb` | {'int': 5403} |
| `windowRouterPssKb` | {'int': 5403} |
| `xfcePanelPssKb` | {'int': 5403} |
| `xvfbPssKb` | {'int': 5403} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1205} |
| `kind` | {'str': 1205} |
| `source` | {'str': 1205} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5403 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

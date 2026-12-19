# sandbox_telemetry_parse — 2026-12-19 01:27:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6332609 lines=13742
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6177 |
| `process_role_sample` | 6177 |
| `store_fuse_start` | 1378 |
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
| `chromeBrowserPssKb` | {'int': 6177} |
| `chromeGpuPssKb` | {'int': 6177} |
| `chromeOtherPssKb` | {'int': 6177} |
| `chromeProcesses` | {'int': 6177} |
| `chromeProfiles` | {'int': 6177} |
| `chromeRendererMaxPssKb` | {'int': 6177} |
| `chromeRendererPssKb` | {'int': 6177} |
| `chromeRenderers` | {'int': 6177} |
| `chromeTabs` | {'int': 6177} |
| `chromeTabsProbedProfiles` | {'int': 6177} |
| `chromeUtilityPssKb` | {'int': 6177} |
| `desktopPssKb` | {'int': 6177} |
| `hostPssKb` | {'int': 6177} |
| `kind` | {'str': 6177} |
| `memAvailableKb` | {'int': 6177} |
| `memTotalKb` | {'int': 6177} |
| `otherPssKb` | {'int': 6177} |
| `processes` | {'int': 6177} |
| `pssFallbackProcesses` | {'int': 6177} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6177} |
| `boundedLogPssKb` | {'int': 6177} |
| `boxNodeOtherPssKb` | {'int': 6177} |
| `cookiePersistPssKb` | {'int': 6177} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6177} |
| `execDaemonWindowProcesses` | {'int': 6177} |
| `execDaemonWindowPssKb` | {'int': 6177} |
| `kind` | {'str': 6177} |
| `playwrightServerPssKb` | {'int': 6177} |
| `playwrightWorkerPssKb` | {'int': 6177} |
| `sandHostPssKb` | {'int': 6177} |
| `sessionSyncPssKb` | {'int': 6177} |
| `supervisorPssKb` | {'int': 6177} |
| `uaGovernorPssKb` | {'int': 6177} |
| `unrecognizedNodeProcesses` | {'int': 6177} |
| `unrecognizedNodePssKb` | {'int': 6177} |
| `webBotAuthPssKb` | {'int': 6177} |
| `windowRouterPssKb` | {'int': 6177} |
| `xfcePanelPssKb` | {'int': 6177} |
| `xvfbPssKb` | {'int': 6177} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1378} |
| `kind` | {'str': 1378} |
| `source` | {'str': 1378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6177 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

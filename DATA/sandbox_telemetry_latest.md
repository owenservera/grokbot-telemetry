# sandbox_telemetry_parse — 2026-12-16 00:12:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3101982 lines=6790
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3025 |
| `process_role_sample` | 3025 |
| `store_fuse_start` | 730 |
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
| `chromeBrowserPssKb` | {'int': 3025} |
| `chromeGpuPssKb` | {'int': 3025} |
| `chromeOtherPssKb` | {'int': 3025} |
| `chromeProcesses` | {'int': 3025} |
| `chromeProfiles` | {'int': 3025} |
| `chromeRendererMaxPssKb` | {'int': 3025} |
| `chromeRendererPssKb` | {'int': 3025} |
| `chromeRenderers` | {'int': 3025} |
| `chromeTabs` | {'int': 3025} |
| `chromeTabsProbedProfiles` | {'int': 3025} |
| `chromeUtilityPssKb` | {'int': 3025} |
| `desktopPssKb` | {'int': 3025} |
| `hostPssKb` | {'int': 3025} |
| `kind` | {'str': 3025} |
| `memAvailableKb` | {'int': 3025} |
| `memTotalKb` | {'int': 3025} |
| `otherPssKb` | {'int': 3025} |
| `processes` | {'int': 3025} |
| `pssFallbackProcesses` | {'int': 3025} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3025} |
| `boundedLogPssKb` | {'int': 3025} |
| `boxNodeOtherPssKb` | {'int': 3025} |
| `cookiePersistPssKb` | {'int': 3025} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3025} |
| `execDaemonWindowProcesses` | {'int': 3025} |
| `execDaemonWindowPssKb` | {'int': 3025} |
| `kind` | {'str': 3025} |
| `playwrightServerPssKb` | {'int': 3025} |
| `playwrightWorkerPssKb` | {'int': 3025} |
| `sandHostPssKb` | {'int': 3025} |
| `sessionSyncPssKb` | {'int': 3025} |
| `supervisorPssKb` | {'int': 3025} |
| `uaGovernorPssKb` | {'int': 3025} |
| `unrecognizedNodeProcesses` | {'int': 3025} |
| `unrecognizedNodePssKb` | {'int': 3025} |
| `webBotAuthPssKb` | {'int': 3025} |
| `windowRouterPssKb` | {'int': 3025} |
| `xfcePanelPssKb` | {'int': 3025} |
| `xvfbPssKb` | {'int': 3025} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 730} |
| `kind` | {'str': 730} |
| `source` | {'str': 730} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3025 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

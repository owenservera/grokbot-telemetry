# sandbox_telemetry_parse — 2026-12-21 02:25:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6592317 lines=14305
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6431 |
| `process_role_sample` | 6431 |
| `store_fuse_start` | 1431 |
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
| `chromeBrowserPssKb` | {'int': 6431} |
| `chromeGpuPssKb` | {'int': 6431} |
| `chromeOtherPssKb` | {'int': 6431} |
| `chromeProcesses` | {'int': 6431} |
| `chromeProfiles` | {'int': 6431} |
| `chromeRendererMaxPssKb` | {'int': 6431} |
| `chromeRendererPssKb` | {'int': 6431} |
| `chromeRenderers` | {'int': 6431} |
| `chromeTabs` | {'int': 6431} |
| `chromeTabsProbedProfiles` | {'int': 6431} |
| `chromeUtilityPssKb` | {'int': 6431} |
| `desktopPssKb` | {'int': 6431} |
| `hostPssKb` | {'int': 6431} |
| `kind` | {'str': 6431} |
| `memAvailableKb` | {'int': 6431} |
| `memTotalKb` | {'int': 6431} |
| `otherPssKb` | {'int': 6431} |
| `processes` | {'int': 6431} |
| `pssFallbackProcesses` | {'int': 6431} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6431} |
| `boundedLogPssKb` | {'int': 6431} |
| `boxNodeOtherPssKb` | {'int': 6431} |
| `cookiePersistPssKb` | {'int': 6431} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6431} |
| `execDaemonWindowProcesses` | {'int': 6431} |
| `execDaemonWindowPssKb` | {'int': 6431} |
| `kind` | {'str': 6431} |
| `playwrightServerPssKb` | {'int': 6431} |
| `playwrightWorkerPssKb` | {'int': 6431} |
| `sandHostPssKb` | {'int': 6431} |
| `sessionSyncPssKb` | {'int': 6431} |
| `supervisorPssKb` | {'int': 6431} |
| `uaGovernorPssKb` | {'int': 6431} |
| `unrecognizedNodeProcesses` | {'int': 6431} |
| `unrecognizedNodePssKb` | {'int': 6431} |
| `webBotAuthPssKb` | {'int': 6431} |
| `windowRouterPssKb` | {'int': 6431} |
| `xfcePanelPssKb` | {'int': 6431} |
| `xvfbPssKb` | {'int': 6431} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1431} |
| `kind` | {'str': 1431} |
| `source` | {'str': 1431} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6431 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

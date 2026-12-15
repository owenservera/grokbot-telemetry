# sandbox_telemetry_parse — 2026-12-15 10:08:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2480531 lines=5448
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2420 |
| `process_role_sample` | 2420 |
| `store_fuse_start` | 600 |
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
| `chromeBrowserPssKb` | {'int': 2420} |
| `chromeGpuPssKb` | {'int': 2420} |
| `chromeOtherPssKb` | {'int': 2420} |
| `chromeProcesses` | {'int': 2420} |
| `chromeProfiles` | {'int': 2420} |
| `chromeRendererMaxPssKb` | {'int': 2420} |
| `chromeRendererPssKb` | {'int': 2420} |
| `chromeRenderers` | {'int': 2420} |
| `chromeTabs` | {'int': 2420} |
| `chromeTabsProbedProfiles` | {'int': 2420} |
| `chromeUtilityPssKb` | {'int': 2420} |
| `desktopPssKb` | {'int': 2420} |
| `hostPssKb` | {'int': 2420} |
| `kind` | {'str': 2420} |
| `memAvailableKb` | {'int': 2420} |
| `memTotalKb` | {'int': 2420} |
| `otherPssKb` | {'int': 2420} |
| `processes` | {'int': 2420} |
| `pssFallbackProcesses` | {'int': 2420} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2420} |
| `boundedLogPssKb` | {'int': 2420} |
| `boxNodeOtherPssKb` | {'int': 2420} |
| `cookiePersistPssKb` | {'int': 2420} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2420} |
| `execDaemonWindowProcesses` | {'int': 2420} |
| `execDaemonWindowPssKb` | {'int': 2420} |
| `kind` | {'str': 2420} |
| `playwrightServerPssKb` | {'int': 2420} |
| `playwrightWorkerPssKb` | {'int': 2420} |
| `sandHostPssKb` | {'int': 2420} |
| `sessionSyncPssKb` | {'int': 2420} |
| `supervisorPssKb` | {'int': 2420} |
| `uaGovernorPssKb` | {'int': 2420} |
| `unrecognizedNodeProcesses` | {'int': 2420} |
| `unrecognizedNodePssKb` | {'int': 2420} |
| `webBotAuthPssKb` | {'int': 2420} |
| `windowRouterPssKb` | {'int': 2420} |
| `xfcePanelPssKb` | {'int': 2420} |
| `xvfbPssKb` | {'int': 2420} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 600} |
| `kind` | {'str': 600} |
| `source` | {'str': 600} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2420 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

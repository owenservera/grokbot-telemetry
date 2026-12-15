# sandbox_telemetry_parse — 2026-12-15 15:16:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2706528 lines=5938
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2640 |
| `process_role_sample` | 2640 |
| `store_fuse_start` | 650 |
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
| `chromeBrowserPssKb` | {'int': 2640} |
| `chromeGpuPssKb` | {'int': 2640} |
| `chromeOtherPssKb` | {'int': 2640} |
| `chromeProcesses` | {'int': 2640} |
| `chromeProfiles` | {'int': 2640} |
| `chromeRendererMaxPssKb` | {'int': 2640} |
| `chromeRendererPssKb` | {'int': 2640} |
| `chromeRenderers` | {'int': 2640} |
| `chromeTabs` | {'int': 2640} |
| `chromeTabsProbedProfiles` | {'int': 2640} |
| `chromeUtilityPssKb` | {'int': 2640} |
| `desktopPssKb` | {'int': 2640} |
| `hostPssKb` | {'int': 2640} |
| `kind` | {'str': 2640} |
| `memAvailableKb` | {'int': 2640} |
| `memTotalKb` | {'int': 2640} |
| `otherPssKb` | {'int': 2640} |
| `processes` | {'int': 2640} |
| `pssFallbackProcesses` | {'int': 2640} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2640} |
| `boundedLogPssKb` | {'int': 2640} |
| `boxNodeOtherPssKb` | {'int': 2640} |
| `cookiePersistPssKb` | {'int': 2640} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2640} |
| `execDaemonWindowProcesses` | {'int': 2640} |
| `execDaemonWindowPssKb` | {'int': 2640} |
| `kind` | {'str': 2640} |
| `playwrightServerPssKb` | {'int': 2640} |
| `playwrightWorkerPssKb` | {'int': 2640} |
| `sandHostPssKb` | {'int': 2640} |
| `sessionSyncPssKb` | {'int': 2640} |
| `supervisorPssKb` | {'int': 2640} |
| `uaGovernorPssKb` | {'int': 2640} |
| `unrecognizedNodeProcesses` | {'int': 2640} |
| `unrecognizedNodePssKb` | {'int': 2640} |
| `webBotAuthPssKb` | {'int': 2640} |
| `windowRouterPssKb` | {'int': 2640} |
| `xfcePanelPssKb` | {'int': 2640} |
| `xvfbPssKb` | {'int': 2640} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 650} |
| `kind` | {'str': 650} |
| `source` | {'str': 650} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2640 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-17 10:02:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4621589 lines=10044
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4506 |
| `process_role_sample` | 4506 |
| `store_fuse_start` | 1022 |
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
| `chromeBrowserPssKb` | {'int': 4506} |
| `chromeGpuPssKb` | {'int': 4506} |
| `chromeOtherPssKb` | {'int': 4506} |
| `chromeProcesses` | {'int': 4506} |
| `chromeProfiles` | {'int': 4506} |
| `chromeRendererMaxPssKb` | {'int': 4506} |
| `chromeRendererPssKb` | {'int': 4506} |
| `chromeRenderers` | {'int': 4506} |
| `chromeTabs` | {'int': 4506} |
| `chromeTabsProbedProfiles` | {'int': 4506} |
| `chromeUtilityPssKb` | {'int': 4506} |
| `desktopPssKb` | {'int': 4506} |
| `hostPssKb` | {'int': 4506} |
| `kind` | {'str': 4506} |
| `memAvailableKb` | {'int': 4506} |
| `memTotalKb` | {'int': 4506} |
| `otherPssKb` | {'int': 4506} |
| `processes` | {'int': 4506} |
| `pssFallbackProcesses` | {'int': 4506} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4506} |
| `boundedLogPssKb` | {'int': 4506} |
| `boxNodeOtherPssKb` | {'int': 4506} |
| `cookiePersistPssKb` | {'int': 4506} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4506} |
| `execDaemonWindowProcesses` | {'int': 4506} |
| `execDaemonWindowPssKb` | {'int': 4506} |
| `kind` | {'str': 4506} |
| `playwrightServerPssKb` | {'int': 4506} |
| `playwrightWorkerPssKb` | {'int': 4506} |
| `sandHostPssKb` | {'int': 4506} |
| `sessionSyncPssKb` | {'int': 4506} |
| `supervisorPssKb` | {'int': 4506} |
| `uaGovernorPssKb` | {'int': 4506} |
| `unrecognizedNodeProcesses` | {'int': 4506} |
| `unrecognizedNodePssKb` | {'int': 4506} |
| `webBotAuthPssKb` | {'int': 4506} |
| `windowRouterPssKb` | {'int': 4506} |
| `xfcePanelPssKb` | {'int': 4506} |
| `xvfbPssKb` | {'int': 4506} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1022} |
| `kind` | {'str': 1022} |
| `source` | {'str': 1022} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4506 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

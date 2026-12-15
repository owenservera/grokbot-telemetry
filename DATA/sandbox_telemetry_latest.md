# sandbox_telemetry_parse — 2026-12-15 15:13:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2703424 lines=5931
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2637 |
| `process_role_sample` | 2637 |
| `store_fuse_start` | 649 |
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
| `chromeBrowserPssKb` | {'int': 2637} |
| `chromeGpuPssKb` | {'int': 2637} |
| `chromeOtherPssKb` | {'int': 2637} |
| `chromeProcesses` | {'int': 2637} |
| `chromeProfiles` | {'int': 2637} |
| `chromeRendererMaxPssKb` | {'int': 2637} |
| `chromeRendererPssKb` | {'int': 2637} |
| `chromeRenderers` | {'int': 2637} |
| `chromeTabs` | {'int': 2637} |
| `chromeTabsProbedProfiles` | {'int': 2637} |
| `chromeUtilityPssKb` | {'int': 2637} |
| `desktopPssKb` | {'int': 2637} |
| `hostPssKb` | {'int': 2637} |
| `kind` | {'str': 2637} |
| `memAvailableKb` | {'int': 2637} |
| `memTotalKb` | {'int': 2637} |
| `otherPssKb` | {'int': 2637} |
| `processes` | {'int': 2637} |
| `pssFallbackProcesses` | {'int': 2637} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2637} |
| `boundedLogPssKb` | {'int': 2637} |
| `boxNodeOtherPssKb` | {'int': 2637} |
| `cookiePersistPssKb` | {'int': 2637} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2637} |
| `execDaemonWindowProcesses` | {'int': 2637} |
| `execDaemonWindowPssKb` | {'int': 2637} |
| `kind` | {'str': 2637} |
| `playwrightServerPssKb` | {'int': 2637} |
| `playwrightWorkerPssKb` | {'int': 2637} |
| `sandHostPssKb` | {'int': 2637} |
| `sessionSyncPssKb` | {'int': 2637} |
| `supervisorPssKb` | {'int': 2637} |
| `uaGovernorPssKb` | {'int': 2637} |
| `unrecognizedNodeProcesses` | {'int': 2637} |
| `unrecognizedNodePssKb` | {'int': 2637} |
| `webBotAuthPssKb` | {'int': 2637} |
| `windowRouterPssKb` | {'int': 2637} |
| `xfcePanelPssKb` | {'int': 2637} |
| `xvfbPssKb` | {'int': 2637} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 649} |
| `kind` | {'str': 649} |
| `source` | {'str': 649} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2637 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

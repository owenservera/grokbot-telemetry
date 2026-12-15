# sandbox_telemetry_parse — 2026-12-15 12:58:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2608907 lines=5726
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2545 |
| `process_role_sample` | 2545 |
| `store_fuse_start` | 628 |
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
| `chromeBrowserPssKb` | {'int': 2545} |
| `chromeGpuPssKb` | {'int': 2545} |
| `chromeOtherPssKb` | {'int': 2545} |
| `chromeProcesses` | {'int': 2545} |
| `chromeProfiles` | {'int': 2545} |
| `chromeRendererMaxPssKb` | {'int': 2545} |
| `chromeRendererPssKb` | {'int': 2545} |
| `chromeRenderers` | {'int': 2545} |
| `chromeTabs` | {'int': 2545} |
| `chromeTabsProbedProfiles` | {'int': 2545} |
| `chromeUtilityPssKb` | {'int': 2545} |
| `desktopPssKb` | {'int': 2545} |
| `hostPssKb` | {'int': 2545} |
| `kind` | {'str': 2545} |
| `memAvailableKb` | {'int': 2545} |
| `memTotalKb` | {'int': 2545} |
| `otherPssKb` | {'int': 2545} |
| `processes` | {'int': 2545} |
| `pssFallbackProcesses` | {'int': 2545} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2545} |
| `boundedLogPssKb` | {'int': 2545} |
| `boxNodeOtherPssKb` | {'int': 2545} |
| `cookiePersistPssKb` | {'int': 2545} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2545} |
| `execDaemonWindowProcesses` | {'int': 2545} |
| `execDaemonWindowPssKb` | {'int': 2545} |
| `kind` | {'str': 2545} |
| `playwrightServerPssKb` | {'int': 2545} |
| `playwrightWorkerPssKb` | {'int': 2545} |
| `sandHostPssKb` | {'int': 2545} |
| `sessionSyncPssKb` | {'int': 2545} |
| `supervisorPssKb` | {'int': 2545} |
| `uaGovernorPssKb` | {'int': 2545} |
| `unrecognizedNodeProcesses` | {'int': 2545} |
| `unrecognizedNodePssKb` | {'int': 2545} |
| `webBotAuthPssKb` | {'int': 2545} |
| `windowRouterPssKb` | {'int': 2545} |
| `xfcePanelPssKb` | {'int': 2545} |
| `xvfbPssKb` | {'int': 2545} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 628} |
| `kind` | {'str': 628} |
| `source` | {'str': 628} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2545 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

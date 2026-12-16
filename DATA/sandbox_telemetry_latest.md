# sandbox_telemetry_parse — 2026-12-16 20:29:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3991629 lines=8695
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3892 |
| `process_role_sample` | 3892 |
| `store_fuse_start` | 901 |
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
| `chromeBrowserPssKb` | {'int': 3892} |
| `chromeGpuPssKb` | {'int': 3892} |
| `chromeOtherPssKb` | {'int': 3892} |
| `chromeProcesses` | {'int': 3892} |
| `chromeProfiles` | {'int': 3892} |
| `chromeRendererMaxPssKb` | {'int': 3892} |
| `chromeRendererPssKb` | {'int': 3892} |
| `chromeRenderers` | {'int': 3892} |
| `chromeTabs` | {'int': 3892} |
| `chromeTabsProbedProfiles` | {'int': 3892} |
| `chromeUtilityPssKb` | {'int': 3892} |
| `desktopPssKb` | {'int': 3892} |
| `hostPssKb` | {'int': 3892} |
| `kind` | {'str': 3892} |
| `memAvailableKb` | {'int': 3892} |
| `memTotalKb` | {'int': 3892} |
| `otherPssKb` | {'int': 3892} |
| `processes` | {'int': 3892} |
| `pssFallbackProcesses` | {'int': 3892} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3892} |
| `boundedLogPssKb` | {'int': 3892} |
| `boxNodeOtherPssKb` | {'int': 3892} |
| `cookiePersistPssKb` | {'int': 3892} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3892} |
| `execDaemonWindowProcesses` | {'int': 3892} |
| `execDaemonWindowPssKb` | {'int': 3892} |
| `kind` | {'str': 3892} |
| `playwrightServerPssKb` | {'int': 3892} |
| `playwrightWorkerPssKb` | {'int': 3892} |
| `sandHostPssKb` | {'int': 3892} |
| `sessionSyncPssKb` | {'int': 3892} |
| `supervisorPssKb` | {'int': 3892} |
| `uaGovernorPssKb` | {'int': 3892} |
| `unrecognizedNodeProcesses` | {'int': 3892} |
| `unrecognizedNodePssKb` | {'int': 3892} |
| `webBotAuthPssKb` | {'int': 3892} |
| `windowRouterPssKb` | {'int': 3892} |
| `xfcePanelPssKb` | {'int': 3892} |
| `xvfbPssKb` | {'int': 3892} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 901} |
| `kind` | {'str': 901} |
| `source` | {'str': 901} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3892 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

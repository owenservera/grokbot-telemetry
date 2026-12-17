# sandbox_telemetry_parse — 2026-12-17 04:12:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4350734 lines=9464
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4242 |
| `process_role_sample` | 4242 |
| `store_fuse_start` | 970 |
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
| `chromeBrowserPssKb` | {'int': 4242} |
| `chromeGpuPssKb` | {'int': 4242} |
| `chromeOtherPssKb` | {'int': 4242} |
| `chromeProcesses` | {'int': 4242} |
| `chromeProfiles` | {'int': 4242} |
| `chromeRendererMaxPssKb` | {'int': 4242} |
| `chromeRendererPssKb` | {'int': 4242} |
| `chromeRenderers` | {'int': 4242} |
| `chromeTabs` | {'int': 4242} |
| `chromeTabsProbedProfiles` | {'int': 4242} |
| `chromeUtilityPssKb` | {'int': 4242} |
| `desktopPssKb` | {'int': 4242} |
| `hostPssKb` | {'int': 4242} |
| `kind` | {'str': 4242} |
| `memAvailableKb` | {'int': 4242} |
| `memTotalKb` | {'int': 4242} |
| `otherPssKb` | {'int': 4242} |
| `processes` | {'int': 4242} |
| `pssFallbackProcesses` | {'int': 4242} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4242} |
| `boundedLogPssKb` | {'int': 4242} |
| `boxNodeOtherPssKb` | {'int': 4242} |
| `cookiePersistPssKb` | {'int': 4242} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4242} |
| `execDaemonWindowProcesses` | {'int': 4242} |
| `execDaemonWindowPssKb` | {'int': 4242} |
| `kind` | {'str': 4242} |
| `playwrightServerPssKb` | {'int': 4242} |
| `playwrightWorkerPssKb` | {'int': 4242} |
| `sandHostPssKb` | {'int': 4242} |
| `sessionSyncPssKb` | {'int': 4242} |
| `supervisorPssKb` | {'int': 4242} |
| `uaGovernorPssKb` | {'int': 4242} |
| `unrecognizedNodeProcesses` | {'int': 4242} |
| `unrecognizedNodePssKb` | {'int': 4242} |
| `webBotAuthPssKb` | {'int': 4242} |
| `windowRouterPssKb` | {'int': 4242} |
| `xfcePanelPssKb` | {'int': 4242} |
| `xvfbPssKb` | {'int': 4242} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 970} |
| `kind` | {'str': 970} |
| `source` | {'str': 970} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4242 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

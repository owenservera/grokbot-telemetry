# sandbox_telemetry_parse — 2026-12-14 16:09:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1720006 lines=3796
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1680 |
| `process_role_sample` | 1680 |
| `store_fuse_start` | 428 |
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
| `chromeBrowserPssKb` | {'int': 1680} |
| `chromeGpuPssKb` | {'int': 1680} |
| `chromeOtherPssKb` | {'int': 1680} |
| `chromeProcesses` | {'int': 1680} |
| `chromeProfiles` | {'int': 1680} |
| `chromeRendererMaxPssKb` | {'int': 1680} |
| `chromeRendererPssKb` | {'int': 1680} |
| `chromeRenderers` | {'int': 1680} |
| `chromeTabs` | {'int': 1680} |
| `chromeTabsProbedProfiles` | {'int': 1680} |
| `chromeUtilityPssKb` | {'int': 1680} |
| `desktopPssKb` | {'int': 1680} |
| `hostPssKb` | {'int': 1680} |
| `kind` | {'str': 1680} |
| `memAvailableKb` | {'int': 1680} |
| `memTotalKb` | {'int': 1680} |
| `otherPssKb` | {'int': 1680} |
| `processes` | {'int': 1680} |
| `pssFallbackProcesses` | {'int': 1680} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1680} |
| `boundedLogPssKb` | {'int': 1680} |
| `boxNodeOtherPssKb` | {'int': 1680} |
| `cookiePersistPssKb` | {'int': 1680} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1680} |
| `execDaemonWindowProcesses` | {'int': 1680} |
| `execDaemonWindowPssKb` | {'int': 1680} |
| `kind` | {'str': 1680} |
| `playwrightServerPssKb` | {'int': 1680} |
| `playwrightWorkerPssKb` | {'int': 1680} |
| `sandHostPssKb` | {'int': 1680} |
| `sessionSyncPssKb` | {'int': 1680} |
| `supervisorPssKb` | {'int': 1680} |
| `uaGovernorPssKb` | {'int': 1680} |
| `unrecognizedNodeProcesses` | {'int': 1680} |
| `unrecognizedNodePssKb` | {'int': 1680} |
| `webBotAuthPssKb` | {'int': 1680} |
| `windowRouterPssKb` | {'int': 1680} |
| `xfcePanelPssKb` | {'int': 1680} |
| `xvfbPssKb` | {'int': 1680} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 428} |
| `kind` | {'str': 428} |
| `source` | {'str': 428} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1680 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-16 19:56:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3965116 lines=8640
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3866 |
| `process_role_sample` | 3866 |
| `store_fuse_start` | 898 |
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
| `chromeBrowserPssKb` | {'int': 3866} |
| `chromeGpuPssKb` | {'int': 3866} |
| `chromeOtherPssKb` | {'int': 3866} |
| `chromeProcesses` | {'int': 3866} |
| `chromeProfiles` | {'int': 3866} |
| `chromeRendererMaxPssKb` | {'int': 3866} |
| `chromeRendererPssKb` | {'int': 3866} |
| `chromeRenderers` | {'int': 3866} |
| `chromeTabs` | {'int': 3866} |
| `chromeTabsProbedProfiles` | {'int': 3866} |
| `chromeUtilityPssKb` | {'int': 3866} |
| `desktopPssKb` | {'int': 3866} |
| `hostPssKb` | {'int': 3866} |
| `kind` | {'str': 3866} |
| `memAvailableKb` | {'int': 3866} |
| `memTotalKb` | {'int': 3866} |
| `otherPssKb` | {'int': 3866} |
| `processes` | {'int': 3866} |
| `pssFallbackProcesses` | {'int': 3866} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3866} |
| `boundedLogPssKb` | {'int': 3866} |
| `boxNodeOtherPssKb` | {'int': 3866} |
| `cookiePersistPssKb` | {'int': 3866} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3866} |
| `execDaemonWindowProcesses` | {'int': 3866} |
| `execDaemonWindowPssKb` | {'int': 3866} |
| `kind` | {'str': 3866} |
| `playwrightServerPssKb` | {'int': 3866} |
| `playwrightWorkerPssKb` | {'int': 3866} |
| `sandHostPssKb` | {'int': 3866} |
| `sessionSyncPssKb` | {'int': 3866} |
| `supervisorPssKb` | {'int': 3866} |
| `uaGovernorPssKb` | {'int': 3866} |
| `unrecognizedNodeProcesses` | {'int': 3866} |
| `unrecognizedNodePssKb` | {'int': 3866} |
| `webBotAuthPssKb` | {'int': 3866} |
| `windowRouterPssKb` | {'int': 3866} |
| `xfcePanelPssKb` | {'int': 3866} |
| `xvfbPssKb` | {'int': 3866} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 898} |
| `kind` | {'str': 898} |
| `source` | {'str': 898} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3866 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-18 19:54:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6095611 lines=13229
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5945 |
| `process_role_sample` | 5945 |
| `store_fuse_start` | 1329 |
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
| `chromeBrowserPssKb` | {'int': 5945} |
| `chromeGpuPssKb` | {'int': 5945} |
| `chromeOtherPssKb` | {'int': 5945} |
| `chromeProcesses` | {'int': 5945} |
| `chromeProfiles` | {'int': 5945} |
| `chromeRendererMaxPssKb` | {'int': 5945} |
| `chromeRendererPssKb` | {'int': 5945} |
| `chromeRenderers` | {'int': 5945} |
| `chromeTabs` | {'int': 5945} |
| `chromeTabsProbedProfiles` | {'int': 5945} |
| `chromeUtilityPssKb` | {'int': 5945} |
| `desktopPssKb` | {'int': 5945} |
| `hostPssKb` | {'int': 5945} |
| `kind` | {'str': 5945} |
| `memAvailableKb` | {'int': 5945} |
| `memTotalKb` | {'int': 5945} |
| `otherPssKb` | {'int': 5945} |
| `processes` | {'int': 5945} |
| `pssFallbackProcesses` | {'int': 5945} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5945} |
| `boundedLogPssKb` | {'int': 5945} |
| `boxNodeOtherPssKb` | {'int': 5945} |
| `cookiePersistPssKb` | {'int': 5945} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5945} |
| `execDaemonWindowProcesses` | {'int': 5945} |
| `execDaemonWindowPssKb` | {'int': 5945} |
| `kind` | {'str': 5945} |
| `playwrightServerPssKb` | {'int': 5945} |
| `playwrightWorkerPssKb` | {'int': 5945} |
| `sandHostPssKb` | {'int': 5945} |
| `sessionSyncPssKb` | {'int': 5945} |
| `supervisorPssKb` | {'int': 5945} |
| `uaGovernorPssKb` | {'int': 5945} |
| `unrecognizedNodeProcesses` | {'int': 5945} |
| `unrecognizedNodePssKb` | {'int': 5945} |
| `webBotAuthPssKb` | {'int': 5945} |
| `windowRouterPssKb` | {'int': 5945} |
| `xfcePanelPssKb` | {'int': 5945} |
| `xvfbPssKb` | {'int': 5945} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1329} |
| `kind` | {'str': 1329} |
| `source` | {'str': 1329} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5945 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

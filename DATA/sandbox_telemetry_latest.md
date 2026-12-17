# sandbox_telemetry_parse — 2026-12-17 10:01:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4620578 lines=10042
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4505 |
| `process_role_sample` | 4505 |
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
| `chromeBrowserPssKb` | {'int': 4505} |
| `chromeGpuPssKb` | {'int': 4505} |
| `chromeOtherPssKb` | {'int': 4505} |
| `chromeProcesses` | {'int': 4505} |
| `chromeProfiles` | {'int': 4505} |
| `chromeRendererMaxPssKb` | {'int': 4505} |
| `chromeRendererPssKb` | {'int': 4505} |
| `chromeRenderers` | {'int': 4505} |
| `chromeTabs` | {'int': 4505} |
| `chromeTabsProbedProfiles` | {'int': 4505} |
| `chromeUtilityPssKb` | {'int': 4505} |
| `desktopPssKb` | {'int': 4505} |
| `hostPssKb` | {'int': 4505} |
| `kind` | {'str': 4505} |
| `memAvailableKb` | {'int': 4505} |
| `memTotalKb` | {'int': 4505} |
| `otherPssKb` | {'int': 4505} |
| `processes` | {'int': 4505} |
| `pssFallbackProcesses` | {'int': 4505} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4505} |
| `boundedLogPssKb` | {'int': 4505} |
| `boxNodeOtherPssKb` | {'int': 4505} |
| `cookiePersistPssKb` | {'int': 4505} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4505} |
| `execDaemonWindowProcesses` | {'int': 4505} |
| `execDaemonWindowPssKb` | {'int': 4505} |
| `kind` | {'str': 4505} |
| `playwrightServerPssKb` | {'int': 4505} |
| `playwrightWorkerPssKb` | {'int': 4505} |
| `sandHostPssKb` | {'int': 4505} |
| `sessionSyncPssKb` | {'int': 4505} |
| `supervisorPssKb` | {'int': 4505} |
| `uaGovernorPssKb` | {'int': 4505} |
| `unrecognizedNodeProcesses` | {'int': 4505} |
| `unrecognizedNodePssKb` | {'int': 4505} |
| `webBotAuthPssKb` | {'int': 4505} |
| `windowRouterPssKb` | {'int': 4505} |
| `xfcePanelPssKb` | {'int': 4505} |
| `xvfbPssKb` | {'int': 4505} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1022} |
| `kind` | {'str': 1022} |
| `source` | {'str': 1022} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4505 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-15 20:55:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2953254 lines=6472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2880 |
| `process_role_sample` | 2880 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2880} |
| `chromeGpuPssKb` | {'int': 2880} |
| `chromeOtherPssKb` | {'int': 2880} |
| `chromeProcesses` | {'int': 2880} |
| `chromeProfiles` | {'int': 2880} |
| `chromeRendererMaxPssKb` | {'int': 2880} |
| `chromeRendererPssKb` | {'int': 2880} |
| `chromeRenderers` | {'int': 2880} |
| `chromeTabs` | {'int': 2880} |
| `chromeTabsProbedProfiles` | {'int': 2880} |
| `chromeUtilityPssKb` | {'int': 2880} |
| `desktopPssKb` | {'int': 2880} |
| `hostPssKb` | {'int': 2880} |
| `kind` | {'str': 2880} |
| `memAvailableKb` | {'int': 2880} |
| `memTotalKb` | {'int': 2880} |
| `otherPssKb` | {'int': 2880} |
| `processes` | {'int': 2880} |
| `pssFallbackProcesses` | {'int': 2880} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2880} |
| `boundedLogPssKb` | {'int': 2880} |
| `boxNodeOtherPssKb` | {'int': 2880} |
| `cookiePersistPssKb` | {'int': 2880} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2880} |
| `execDaemonWindowProcesses` | {'int': 2880} |
| `execDaemonWindowPssKb` | {'int': 2880} |
| `kind` | {'str': 2880} |
| `playwrightServerPssKb` | {'int': 2880} |
| `playwrightWorkerPssKb` | {'int': 2880} |
| `sandHostPssKb` | {'int': 2880} |
| `sessionSyncPssKb` | {'int': 2880} |
| `supervisorPssKb` | {'int': 2880} |
| `uaGovernorPssKb` | {'int': 2880} |
| `unrecognizedNodeProcesses` | {'int': 2880} |
| `unrecognizedNodePssKb` | {'int': 2880} |
| `webBotAuthPssKb` | {'int': 2880} |
| `windowRouterPssKb` | {'int': 2880} |
| `xfcePanelPssKb` | {'int': 2880} |
| `xvfbPssKb` | {'int': 2880} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2880 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

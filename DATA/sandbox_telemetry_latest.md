# sandbox_telemetry_parse — 2026-12-18 22:28:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6205810 lines=13466
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6053 |
| `process_role_sample` | 6053 |
| `store_fuse_start` | 1350 |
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
| `chromeBrowserPssKb` | {'int': 6053} |
| `chromeGpuPssKb` | {'int': 6053} |
| `chromeOtherPssKb` | {'int': 6053} |
| `chromeProcesses` | {'int': 6053} |
| `chromeProfiles` | {'int': 6053} |
| `chromeRendererMaxPssKb` | {'int': 6053} |
| `chromeRendererPssKb` | {'int': 6053} |
| `chromeRenderers` | {'int': 6053} |
| `chromeTabs` | {'int': 6053} |
| `chromeTabsProbedProfiles` | {'int': 6053} |
| `chromeUtilityPssKb` | {'int': 6053} |
| `desktopPssKb` | {'int': 6053} |
| `hostPssKb` | {'int': 6053} |
| `kind` | {'str': 6053} |
| `memAvailableKb` | {'int': 6053} |
| `memTotalKb` | {'int': 6053} |
| `otherPssKb` | {'int': 6053} |
| `processes` | {'int': 6053} |
| `pssFallbackProcesses` | {'int': 6053} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6053} |
| `boundedLogPssKb` | {'int': 6053} |
| `boxNodeOtherPssKb` | {'int': 6053} |
| `cookiePersistPssKb` | {'int': 6053} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6053} |
| `execDaemonWindowProcesses` | {'int': 6053} |
| `execDaemonWindowPssKb` | {'int': 6053} |
| `kind` | {'str': 6053} |
| `playwrightServerPssKb` | {'int': 6053} |
| `playwrightWorkerPssKb` | {'int': 6053} |
| `sandHostPssKb` | {'int': 6053} |
| `sessionSyncPssKb` | {'int': 6053} |
| `supervisorPssKb` | {'int': 6053} |
| `uaGovernorPssKb` | {'int': 6053} |
| `unrecognizedNodeProcesses` | {'int': 6053} |
| `unrecognizedNodePssKb` | {'int': 6053} |
| `webBotAuthPssKb` | {'int': 6053} |
| `windowRouterPssKb` | {'int': 6053} |
| `xfcePanelPssKb` | {'int': 6053} |
| `xvfbPssKb` | {'int': 6053} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1350} |
| `kind` | {'str': 1350} |
| `source` | {'str': 1350} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6053 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

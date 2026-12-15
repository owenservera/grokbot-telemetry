# sandbox_telemetry_parse — 2026-12-15 17:24:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2793309 lines=6131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2724 |
| `process_role_sample` | 2724 |
| `store_fuse_start` | 673 |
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
| `chromeBrowserPssKb` | {'int': 2724} |
| `chromeGpuPssKb` | {'int': 2724} |
| `chromeOtherPssKb` | {'int': 2724} |
| `chromeProcesses` | {'int': 2724} |
| `chromeProfiles` | {'int': 2724} |
| `chromeRendererMaxPssKb` | {'int': 2724} |
| `chromeRendererPssKb` | {'int': 2724} |
| `chromeRenderers` | {'int': 2724} |
| `chromeTabs` | {'int': 2724} |
| `chromeTabsProbedProfiles` | {'int': 2724} |
| `chromeUtilityPssKb` | {'int': 2724} |
| `desktopPssKb` | {'int': 2724} |
| `hostPssKb` | {'int': 2724} |
| `kind` | {'str': 2724} |
| `memAvailableKb` | {'int': 2724} |
| `memTotalKb` | {'int': 2724} |
| `otherPssKb` | {'int': 2724} |
| `processes` | {'int': 2724} |
| `pssFallbackProcesses` | {'int': 2724} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2724} |
| `boundedLogPssKb` | {'int': 2724} |
| `boxNodeOtherPssKb` | {'int': 2724} |
| `cookiePersistPssKb` | {'int': 2724} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2724} |
| `execDaemonWindowProcesses` | {'int': 2724} |
| `execDaemonWindowPssKb` | {'int': 2724} |
| `kind` | {'str': 2724} |
| `playwrightServerPssKb` | {'int': 2724} |
| `playwrightWorkerPssKb` | {'int': 2724} |
| `sandHostPssKb` | {'int': 2724} |
| `sessionSyncPssKb` | {'int': 2724} |
| `supervisorPssKb` | {'int': 2724} |
| `uaGovernorPssKb` | {'int': 2724} |
| `unrecognizedNodeProcesses` | {'int': 2724} |
| `unrecognizedNodePssKb` | {'int': 2724} |
| `webBotAuthPssKb` | {'int': 2724} |
| `windowRouterPssKb` | {'int': 2724} |
| `xfcePanelPssKb` | {'int': 2724} |
| `xvfbPssKb` | {'int': 2724} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 673} |
| `kind` | {'str': 673} |
| `source` | {'str': 673} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2724 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

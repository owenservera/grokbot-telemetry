# sandbox_telemetry_parse — 2026-12-17 10:28:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4641965 lines=10086
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4526 |
| `process_role_sample` | 4526 |
| `store_fuse_start` | 1024 |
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
| `chromeBrowserPssKb` | {'int': 4526} |
| `chromeGpuPssKb` | {'int': 4526} |
| `chromeOtherPssKb` | {'int': 4526} |
| `chromeProcesses` | {'int': 4526} |
| `chromeProfiles` | {'int': 4526} |
| `chromeRendererMaxPssKb` | {'int': 4526} |
| `chromeRendererPssKb` | {'int': 4526} |
| `chromeRenderers` | {'int': 4526} |
| `chromeTabs` | {'int': 4526} |
| `chromeTabsProbedProfiles` | {'int': 4526} |
| `chromeUtilityPssKb` | {'int': 4526} |
| `desktopPssKb` | {'int': 4526} |
| `hostPssKb` | {'int': 4526} |
| `kind` | {'str': 4526} |
| `memAvailableKb` | {'int': 4526} |
| `memTotalKb` | {'int': 4526} |
| `otherPssKb` | {'int': 4526} |
| `processes` | {'int': 4526} |
| `pssFallbackProcesses` | {'int': 4526} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4526} |
| `boundedLogPssKb` | {'int': 4526} |
| `boxNodeOtherPssKb` | {'int': 4526} |
| `cookiePersistPssKb` | {'int': 4526} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4526} |
| `execDaemonWindowProcesses` | {'int': 4526} |
| `execDaemonWindowPssKb` | {'int': 4526} |
| `kind` | {'str': 4526} |
| `playwrightServerPssKb` | {'int': 4526} |
| `playwrightWorkerPssKb` | {'int': 4526} |
| `sandHostPssKb` | {'int': 4526} |
| `sessionSyncPssKb` | {'int': 4526} |
| `supervisorPssKb` | {'int': 4526} |
| `uaGovernorPssKb` | {'int': 4526} |
| `unrecognizedNodeProcesses` | {'int': 4526} |
| `unrecognizedNodePssKb` | {'int': 4526} |
| `webBotAuthPssKb` | {'int': 4526} |
| `windowRouterPssKb` | {'int': 4526} |
| `xfcePanelPssKb` | {'int': 4526} |
| `xvfbPssKb` | {'int': 4526} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4526 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

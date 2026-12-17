# sandbox_telemetry_parse — 2026-12-17 16:01:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4898695 lines=10639
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4776 |
| `process_role_sample` | 4776 |
| `store_fuse_start` | 1077 |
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
| `chromeBrowserPssKb` | {'int': 4776} |
| `chromeGpuPssKb` | {'int': 4776} |
| `chromeOtherPssKb` | {'int': 4776} |
| `chromeProcesses` | {'int': 4776} |
| `chromeProfiles` | {'int': 4776} |
| `chromeRendererMaxPssKb` | {'int': 4776} |
| `chromeRendererPssKb` | {'int': 4776} |
| `chromeRenderers` | {'int': 4776} |
| `chromeTabs` | {'int': 4776} |
| `chromeTabsProbedProfiles` | {'int': 4776} |
| `chromeUtilityPssKb` | {'int': 4776} |
| `desktopPssKb` | {'int': 4776} |
| `hostPssKb` | {'int': 4776} |
| `kind` | {'str': 4776} |
| `memAvailableKb` | {'int': 4776} |
| `memTotalKb` | {'int': 4776} |
| `otherPssKb` | {'int': 4776} |
| `processes` | {'int': 4776} |
| `pssFallbackProcesses` | {'int': 4776} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4776} |
| `boundedLogPssKb` | {'int': 4776} |
| `boxNodeOtherPssKb` | {'int': 4776} |
| `cookiePersistPssKb` | {'int': 4776} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4776} |
| `execDaemonWindowProcesses` | {'int': 4776} |
| `execDaemonWindowPssKb` | {'int': 4776} |
| `kind` | {'str': 4776} |
| `playwrightServerPssKb` | {'int': 4776} |
| `playwrightWorkerPssKb` | {'int': 4776} |
| `sandHostPssKb` | {'int': 4776} |
| `sessionSyncPssKb` | {'int': 4776} |
| `supervisorPssKb` | {'int': 4776} |
| `uaGovernorPssKb` | {'int': 4776} |
| `unrecognizedNodeProcesses` | {'int': 4776} |
| `unrecognizedNodePssKb` | {'int': 4776} |
| `webBotAuthPssKb` | {'int': 4776} |
| `windowRouterPssKb` | {'int': 4776} |
| `xfcePanelPssKb` | {'int': 4776} |
| `xvfbPssKb` | {'int': 4776} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1077} |
| `kind` | {'str': 1077} |
| `source` | {'str': 1077} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4776 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

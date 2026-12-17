# sandbox_telemetry_parse — 2026-12-17 15:53:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4892481 lines=10625
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4770 |
| `process_role_sample` | 4770 |
| `store_fuse_start` | 1075 |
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
| `chromeBrowserPssKb` | {'int': 4770} |
| `chromeGpuPssKb` | {'int': 4770} |
| `chromeOtherPssKb` | {'int': 4770} |
| `chromeProcesses` | {'int': 4770} |
| `chromeProfiles` | {'int': 4770} |
| `chromeRendererMaxPssKb` | {'int': 4770} |
| `chromeRendererPssKb` | {'int': 4770} |
| `chromeRenderers` | {'int': 4770} |
| `chromeTabs` | {'int': 4770} |
| `chromeTabsProbedProfiles` | {'int': 4770} |
| `chromeUtilityPssKb` | {'int': 4770} |
| `desktopPssKb` | {'int': 4770} |
| `hostPssKb` | {'int': 4770} |
| `kind` | {'str': 4770} |
| `memAvailableKb` | {'int': 4770} |
| `memTotalKb` | {'int': 4770} |
| `otherPssKb` | {'int': 4770} |
| `processes` | {'int': 4770} |
| `pssFallbackProcesses` | {'int': 4770} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4770} |
| `boundedLogPssKb` | {'int': 4770} |
| `boxNodeOtherPssKb` | {'int': 4770} |
| `cookiePersistPssKb` | {'int': 4770} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4770} |
| `execDaemonWindowProcesses` | {'int': 4770} |
| `execDaemonWindowPssKb` | {'int': 4770} |
| `kind` | {'str': 4770} |
| `playwrightServerPssKb` | {'int': 4770} |
| `playwrightWorkerPssKb` | {'int': 4770} |
| `sandHostPssKb` | {'int': 4770} |
| `sessionSyncPssKb` | {'int': 4770} |
| `supervisorPssKb` | {'int': 4770} |
| `uaGovernorPssKb` | {'int': 4770} |
| `unrecognizedNodeProcesses` | {'int': 4770} |
| `unrecognizedNodePssKb` | {'int': 4770} |
| `webBotAuthPssKb` | {'int': 4770} |
| `windowRouterPssKb` | {'int': 4770} |
| `xfcePanelPssKb` | {'int': 4770} |
| `xvfbPssKb` | {'int': 4770} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1075} |
| `kind` | {'str': 1075} |
| `source` | {'str': 1075} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4770 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

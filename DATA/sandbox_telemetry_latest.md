# sandbox_telemetry_parse — 2026-12-19 05:40:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6513394 lines=14133
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6354 |
| `process_role_sample` | 6354 |
| `store_fuse_start` | 1415 |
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
| `chromeBrowserPssKb` | {'int': 6354} |
| `chromeGpuPssKb` | {'int': 6354} |
| `chromeOtherPssKb` | {'int': 6354} |
| `chromeProcesses` | {'int': 6354} |
| `chromeProfiles` | {'int': 6354} |
| `chromeRendererMaxPssKb` | {'int': 6354} |
| `chromeRendererPssKb` | {'int': 6354} |
| `chromeRenderers` | {'int': 6354} |
| `chromeTabs` | {'int': 6354} |
| `chromeTabsProbedProfiles` | {'int': 6354} |
| `chromeUtilityPssKb` | {'int': 6354} |
| `desktopPssKb` | {'int': 6354} |
| `hostPssKb` | {'int': 6354} |
| `kind` | {'str': 6354} |
| `memAvailableKb` | {'int': 6354} |
| `memTotalKb` | {'int': 6354} |
| `otherPssKb` | {'int': 6354} |
| `processes` | {'int': 6354} |
| `pssFallbackProcesses` | {'int': 6354} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6354} |
| `boundedLogPssKb` | {'int': 6354} |
| `boxNodeOtherPssKb` | {'int': 6354} |
| `cookiePersistPssKb` | {'int': 6354} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6354} |
| `execDaemonWindowProcesses` | {'int': 6354} |
| `execDaemonWindowPssKb` | {'int': 6354} |
| `kind` | {'str': 6354} |
| `playwrightServerPssKb` | {'int': 6354} |
| `playwrightWorkerPssKb` | {'int': 6354} |
| `sandHostPssKb` | {'int': 6354} |
| `sessionSyncPssKb` | {'int': 6354} |
| `supervisorPssKb` | {'int': 6354} |
| `uaGovernorPssKb` | {'int': 6354} |
| `unrecognizedNodeProcesses` | {'int': 6354} |
| `unrecognizedNodePssKb` | {'int': 6354} |
| `webBotAuthPssKb` | {'int': 6354} |
| `windowRouterPssKb` | {'int': 6354} |
| `xfcePanelPssKb` | {'int': 6354} |
| `xvfbPssKb` | {'int': 6354} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1415} |
| `kind` | {'str': 1415} |
| `source` | {'str': 1415} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6354 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

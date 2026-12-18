# sandbox_telemetry_parse — 2026-12-18 03:21:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5395124 lines=11708
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5260 |
| `process_role_sample` | 5260 |
| `store_fuse_start` | 1178 |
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
| `chromeBrowserPssKb` | {'int': 5260} |
| `chromeGpuPssKb` | {'int': 5260} |
| `chromeOtherPssKb` | {'int': 5260} |
| `chromeProcesses` | {'int': 5260} |
| `chromeProfiles` | {'int': 5260} |
| `chromeRendererMaxPssKb` | {'int': 5260} |
| `chromeRendererPssKb` | {'int': 5260} |
| `chromeRenderers` | {'int': 5260} |
| `chromeTabs` | {'int': 5260} |
| `chromeTabsProbedProfiles` | {'int': 5260} |
| `chromeUtilityPssKb` | {'int': 5260} |
| `desktopPssKb` | {'int': 5260} |
| `hostPssKb` | {'int': 5260} |
| `kind` | {'str': 5260} |
| `memAvailableKb` | {'int': 5260} |
| `memTotalKb` | {'int': 5260} |
| `otherPssKb` | {'int': 5260} |
| `processes` | {'int': 5260} |
| `pssFallbackProcesses` | {'int': 5260} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5260} |
| `boundedLogPssKb` | {'int': 5260} |
| `boxNodeOtherPssKb` | {'int': 5260} |
| `cookiePersistPssKb` | {'int': 5260} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5260} |
| `execDaemonWindowProcesses` | {'int': 5260} |
| `execDaemonWindowPssKb` | {'int': 5260} |
| `kind` | {'str': 5260} |
| `playwrightServerPssKb` | {'int': 5260} |
| `playwrightWorkerPssKb` | {'int': 5260} |
| `sandHostPssKb` | {'int': 5260} |
| `sessionSyncPssKb` | {'int': 5260} |
| `supervisorPssKb` | {'int': 5260} |
| `uaGovernorPssKb` | {'int': 5260} |
| `unrecognizedNodeProcesses` | {'int': 5260} |
| `unrecognizedNodePssKb` | {'int': 5260} |
| `webBotAuthPssKb` | {'int': 5260} |
| `windowRouterPssKb` | {'int': 5260} |
| `xfcePanelPssKb` | {'int': 5260} |
| `xvfbPssKb` | {'int': 5260} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1178} |
| `kind` | {'str': 1178} |
| `source` | {'str': 1178} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5260 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

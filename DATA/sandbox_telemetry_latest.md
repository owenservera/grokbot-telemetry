# sandbox_telemetry_parse — 2026-12-16 23:28:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4136099 lines=9002
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4033 |
| `process_role_sample` | 4033 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4033} |
| `chromeGpuPssKb` | {'int': 4033} |
| `chromeOtherPssKb` | {'int': 4033} |
| `chromeProcesses` | {'int': 4033} |
| `chromeProfiles` | {'int': 4033} |
| `chromeRendererMaxPssKb` | {'int': 4033} |
| `chromeRendererPssKb` | {'int': 4033} |
| `chromeRenderers` | {'int': 4033} |
| `chromeTabs` | {'int': 4033} |
| `chromeTabsProbedProfiles` | {'int': 4033} |
| `chromeUtilityPssKb` | {'int': 4033} |
| `desktopPssKb` | {'int': 4033} |
| `hostPssKb` | {'int': 4033} |
| `kind` | {'str': 4033} |
| `memAvailableKb` | {'int': 4033} |
| `memTotalKb` | {'int': 4033} |
| `otherPssKb` | {'int': 4033} |
| `processes` | {'int': 4033} |
| `pssFallbackProcesses` | {'int': 4033} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4033} |
| `boundedLogPssKb` | {'int': 4033} |
| `boxNodeOtherPssKb` | {'int': 4033} |
| `cookiePersistPssKb` | {'int': 4033} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4033} |
| `execDaemonWindowProcesses` | {'int': 4033} |
| `execDaemonWindowPssKb` | {'int': 4033} |
| `kind` | {'str': 4033} |
| `playwrightServerPssKb` | {'int': 4033} |
| `playwrightWorkerPssKb` | {'int': 4033} |
| `sandHostPssKb` | {'int': 4033} |
| `sessionSyncPssKb` | {'int': 4033} |
| `supervisorPssKb` | {'int': 4033} |
| `uaGovernorPssKb` | {'int': 4033} |
| `unrecognizedNodeProcesses` | {'int': 4033} |
| `unrecognizedNodePssKb` | {'int': 4033} |
| `webBotAuthPssKb` | {'int': 4033} |
| `windowRouterPssKb` | {'int': 4033} |
| `xfcePanelPssKb` | {'int': 4033} |
| `xvfbPssKb` | {'int': 4033} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4033 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

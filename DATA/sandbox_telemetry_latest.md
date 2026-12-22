# sandbox_telemetry_parse — 2026-12-22 12:03:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7533011 lines=16342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7350 |
| `process_role_sample` | 7350 |
| `store_fuse_start` | 1630 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7350} |
| `chromeGpuPssKb` | {'int': 7350} |
| `chromeOtherPssKb` | {'int': 7350} |
| `chromeProcesses` | {'int': 7350} |
| `chromeProfiles` | {'int': 7350} |
| `chromeRendererMaxPssKb` | {'int': 7350} |
| `chromeRendererPssKb` | {'int': 7350} |
| `chromeRenderers` | {'int': 7350} |
| `chromeTabs` | {'int': 7350} |
| `chromeTabsProbedProfiles` | {'int': 7350} |
| `chromeUtilityPssKb` | {'int': 7350} |
| `desktopPssKb` | {'int': 7350} |
| `hostPssKb` | {'int': 7350} |
| `kind` | {'str': 7350} |
| `memAvailableKb` | {'int': 7350} |
| `memTotalKb` | {'int': 7350} |
| `otherPssKb` | {'int': 7350} |
| `processes` | {'int': 7350} |
| `pssFallbackProcesses` | {'int': 7350} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7350} |
| `boundedLogPssKb` | {'int': 7350} |
| `boxNodeOtherPssKb` | {'int': 7350} |
| `cookiePersistPssKb` | {'int': 7350} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7350} |
| `execDaemonWindowProcesses` | {'int': 7350} |
| `execDaemonWindowPssKb` | {'int': 7350} |
| `kind` | {'str': 7350} |
| `playwrightServerPssKb` | {'int': 7350} |
| `playwrightWorkerPssKb` | {'int': 7350} |
| `sandHostPssKb` | {'int': 7350} |
| `sessionSyncPssKb` | {'int': 7350} |
| `supervisorPssKb` | {'int': 7350} |
| `uaGovernorPssKb` | {'int': 7350} |
| `unrecognizedNodeProcesses` | {'int': 7350} |
| `unrecognizedNodePssKb` | {'int': 7350} |
| `webBotAuthPssKb` | {'int': 7350} |
| `windowRouterPssKb` | {'int': 7350} |
| `xfcePanelPssKb` | {'int': 7350} |
| `xvfbPssKb` | {'int': 7350} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1630} |
| `kind` | {'str': 1630} |
| `source` | {'str': 1630} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7350 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

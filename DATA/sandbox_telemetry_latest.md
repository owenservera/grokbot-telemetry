# sandbox_telemetry_parse — 2026-12-22 12:05:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7535033 lines=16346
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7352 |
| `process_role_sample` | 7352 |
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
| `chromeBrowserPssKb` | {'int': 7352} |
| `chromeGpuPssKb` | {'int': 7352} |
| `chromeOtherPssKb` | {'int': 7352} |
| `chromeProcesses` | {'int': 7352} |
| `chromeProfiles` | {'int': 7352} |
| `chromeRendererMaxPssKb` | {'int': 7352} |
| `chromeRendererPssKb` | {'int': 7352} |
| `chromeRenderers` | {'int': 7352} |
| `chromeTabs` | {'int': 7352} |
| `chromeTabsProbedProfiles` | {'int': 7352} |
| `chromeUtilityPssKb` | {'int': 7352} |
| `desktopPssKb` | {'int': 7352} |
| `hostPssKb` | {'int': 7352} |
| `kind` | {'str': 7352} |
| `memAvailableKb` | {'int': 7352} |
| `memTotalKb` | {'int': 7352} |
| `otherPssKb` | {'int': 7352} |
| `processes` | {'int': 7352} |
| `pssFallbackProcesses` | {'int': 7352} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7352} |
| `boundedLogPssKb` | {'int': 7352} |
| `boxNodeOtherPssKb` | {'int': 7352} |
| `cookiePersistPssKb` | {'int': 7352} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7352} |
| `execDaemonWindowProcesses` | {'int': 7352} |
| `execDaemonWindowPssKb` | {'int': 7352} |
| `kind` | {'str': 7352} |
| `playwrightServerPssKb` | {'int': 7352} |
| `playwrightWorkerPssKb` | {'int': 7352} |
| `sandHostPssKb` | {'int': 7352} |
| `sessionSyncPssKb` | {'int': 7352} |
| `supervisorPssKb` | {'int': 7352} |
| `uaGovernorPssKb` | {'int': 7352} |
| `unrecognizedNodeProcesses` | {'int': 7352} |
| `unrecognizedNodePssKb` | {'int': 7352} |
| `webBotAuthPssKb` | {'int': 7352} |
| `windowRouterPssKb` | {'int': 7352} |
| `xfcePanelPssKb` | {'int': 7352} |
| `xvfbPssKb` | {'int': 7352} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1630} |
| `kind` | {'str': 1630} |
| `source` | {'str': 1630} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7352 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

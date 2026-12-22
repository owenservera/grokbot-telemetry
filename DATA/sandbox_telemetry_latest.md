# sandbox_telemetry_parse — 2026-12-22 12:38:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7558739 lines=16398
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7375 |
| `process_role_sample` | 7375 |
| `store_fuse_start` | 1636 |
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
| `chromeBrowserPssKb` | {'int': 7375} |
| `chromeGpuPssKb` | {'int': 7375} |
| `chromeOtherPssKb` | {'int': 7375} |
| `chromeProcesses` | {'int': 7375} |
| `chromeProfiles` | {'int': 7375} |
| `chromeRendererMaxPssKb` | {'int': 7375} |
| `chromeRendererPssKb` | {'int': 7375} |
| `chromeRenderers` | {'int': 7375} |
| `chromeTabs` | {'int': 7375} |
| `chromeTabsProbedProfiles` | {'int': 7375} |
| `chromeUtilityPssKb` | {'int': 7375} |
| `desktopPssKb` | {'int': 7375} |
| `hostPssKb` | {'int': 7375} |
| `kind` | {'str': 7375} |
| `memAvailableKb` | {'int': 7375} |
| `memTotalKb` | {'int': 7375} |
| `otherPssKb` | {'int': 7375} |
| `processes` | {'int': 7375} |
| `pssFallbackProcesses` | {'int': 7375} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7375} |
| `boundedLogPssKb` | {'int': 7375} |
| `boxNodeOtherPssKb` | {'int': 7375} |
| `cookiePersistPssKb` | {'int': 7375} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7375} |
| `execDaemonWindowProcesses` | {'int': 7375} |
| `execDaemonWindowPssKb` | {'int': 7375} |
| `kind` | {'str': 7375} |
| `playwrightServerPssKb` | {'int': 7375} |
| `playwrightWorkerPssKb` | {'int': 7375} |
| `sandHostPssKb` | {'int': 7375} |
| `sessionSyncPssKb` | {'int': 7375} |
| `supervisorPssKb` | {'int': 7375} |
| `uaGovernorPssKb` | {'int': 7375} |
| `unrecognizedNodeProcesses` | {'int': 7375} |
| `unrecognizedNodePssKb` | {'int': 7375} |
| `webBotAuthPssKb` | {'int': 7375} |
| `windowRouterPssKb` | {'int': 7375} |
| `xfcePanelPssKb` | {'int': 7375} |
| `xvfbPssKb` | {'int': 7375} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1636} |
| `kind` | {'str': 1636} |
| `source` | {'str': 1636} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7375 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

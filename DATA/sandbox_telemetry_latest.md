# sandbox_telemetry_parse — 2026-12-21 18:29:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6801648 lines=14751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6636 |
| `process_role_sample` | 6636 |
| `store_fuse_start` | 1467 |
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
| `chromeBrowserPssKb` | {'int': 6636} |
| `chromeGpuPssKb` | {'int': 6636} |
| `chromeOtherPssKb` | {'int': 6636} |
| `chromeProcesses` | {'int': 6636} |
| `chromeProfiles` | {'int': 6636} |
| `chromeRendererMaxPssKb` | {'int': 6636} |
| `chromeRendererPssKb` | {'int': 6636} |
| `chromeRenderers` | {'int': 6636} |
| `chromeTabs` | {'int': 6636} |
| `chromeTabsProbedProfiles` | {'int': 6636} |
| `chromeUtilityPssKb` | {'int': 6636} |
| `desktopPssKb` | {'int': 6636} |
| `hostPssKb` | {'int': 6636} |
| `kind` | {'str': 6636} |
| `memAvailableKb` | {'int': 6636} |
| `memTotalKb` | {'int': 6636} |
| `otherPssKb` | {'int': 6636} |
| `processes` | {'int': 6636} |
| `pssFallbackProcesses` | {'int': 6636} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6636} |
| `boundedLogPssKb` | {'int': 6636} |
| `boxNodeOtherPssKb` | {'int': 6636} |
| `cookiePersistPssKb` | {'int': 6636} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6636} |
| `execDaemonWindowProcesses` | {'int': 6636} |
| `execDaemonWindowPssKb` | {'int': 6636} |
| `kind` | {'str': 6636} |
| `playwrightServerPssKb` | {'int': 6636} |
| `playwrightWorkerPssKb` | {'int': 6636} |
| `sandHostPssKb` | {'int': 6636} |
| `sessionSyncPssKb` | {'int': 6636} |
| `supervisorPssKb` | {'int': 6636} |
| `uaGovernorPssKb` | {'int': 6636} |
| `unrecognizedNodeProcesses` | {'int': 6636} |
| `unrecognizedNodePssKb` | {'int': 6636} |
| `webBotAuthPssKb` | {'int': 6636} |
| `windowRouterPssKb` | {'int': 6636} |
| `xfcePanelPssKb` | {'int': 6636} |
| `xvfbPssKb` | {'int': 6636} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1467} |
| `kind` | {'str': 1467} |
| `source` | {'str': 1467} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6636 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

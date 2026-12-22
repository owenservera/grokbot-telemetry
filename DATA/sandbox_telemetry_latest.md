# sandbox_telemetry_parse — 2026-12-22 02:01:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7126492 lines=15454
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6954 |
| `process_role_sample` | 6954 |
| `store_fuse_start` | 1534 |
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
| `chromeBrowserPssKb` | {'int': 6954} |
| `chromeGpuPssKb` | {'int': 6954} |
| `chromeOtherPssKb` | {'int': 6954} |
| `chromeProcesses` | {'int': 6954} |
| `chromeProfiles` | {'int': 6954} |
| `chromeRendererMaxPssKb` | {'int': 6954} |
| `chromeRendererPssKb` | {'int': 6954} |
| `chromeRenderers` | {'int': 6954} |
| `chromeTabs` | {'int': 6954} |
| `chromeTabsProbedProfiles` | {'int': 6954} |
| `chromeUtilityPssKb` | {'int': 6954} |
| `desktopPssKb` | {'int': 6954} |
| `hostPssKb` | {'int': 6954} |
| `kind` | {'str': 6954} |
| `memAvailableKb` | {'int': 6954} |
| `memTotalKb` | {'int': 6954} |
| `otherPssKb` | {'int': 6954} |
| `processes` | {'int': 6954} |
| `pssFallbackProcesses` | {'int': 6954} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6954} |
| `boundedLogPssKb` | {'int': 6954} |
| `boxNodeOtherPssKb` | {'int': 6954} |
| `cookiePersistPssKb` | {'int': 6954} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6954} |
| `execDaemonWindowProcesses` | {'int': 6954} |
| `execDaemonWindowPssKb` | {'int': 6954} |
| `kind` | {'str': 6954} |
| `playwrightServerPssKb` | {'int': 6954} |
| `playwrightWorkerPssKb` | {'int': 6954} |
| `sandHostPssKb` | {'int': 6954} |
| `sessionSyncPssKb` | {'int': 6954} |
| `supervisorPssKb` | {'int': 6954} |
| `uaGovernorPssKb` | {'int': 6954} |
| `unrecognizedNodeProcesses` | {'int': 6954} |
| `unrecognizedNodePssKb` | {'int': 6954} |
| `webBotAuthPssKb` | {'int': 6954} |
| `windowRouterPssKb` | {'int': 6954} |
| `xfcePanelPssKb` | {'int': 6954} |
| `xvfbPssKb` | {'int': 6954} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1534} |
| `kind` | {'str': 1534} |
| `source` | {'str': 1534} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6954 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

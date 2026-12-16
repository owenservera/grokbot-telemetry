# sandbox_telemetry_parse — 2026-12-16 19:03:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3927021 lines=8557
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3829 |
| `process_role_sample` | 3829 |
| `store_fuse_start` | 889 |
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
| `chromeBrowserPssKb` | {'int': 3829} |
| `chromeGpuPssKb` | {'int': 3829} |
| `chromeOtherPssKb` | {'int': 3829} |
| `chromeProcesses` | {'int': 3829} |
| `chromeProfiles` | {'int': 3829} |
| `chromeRendererMaxPssKb` | {'int': 3829} |
| `chromeRendererPssKb` | {'int': 3829} |
| `chromeRenderers` | {'int': 3829} |
| `chromeTabs` | {'int': 3829} |
| `chromeTabsProbedProfiles` | {'int': 3829} |
| `chromeUtilityPssKb` | {'int': 3829} |
| `desktopPssKb` | {'int': 3829} |
| `hostPssKb` | {'int': 3829} |
| `kind` | {'str': 3829} |
| `memAvailableKb` | {'int': 3829} |
| `memTotalKb` | {'int': 3829} |
| `otherPssKb` | {'int': 3829} |
| `processes` | {'int': 3829} |
| `pssFallbackProcesses` | {'int': 3829} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3829} |
| `boundedLogPssKb` | {'int': 3829} |
| `boxNodeOtherPssKb` | {'int': 3829} |
| `cookiePersistPssKb` | {'int': 3829} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3829} |
| `execDaemonWindowProcesses` | {'int': 3829} |
| `execDaemonWindowPssKb` | {'int': 3829} |
| `kind` | {'str': 3829} |
| `playwrightServerPssKb` | {'int': 3829} |
| `playwrightWorkerPssKb` | {'int': 3829} |
| `sandHostPssKb` | {'int': 3829} |
| `sessionSyncPssKb` | {'int': 3829} |
| `supervisorPssKb` | {'int': 3829} |
| `uaGovernorPssKb` | {'int': 3829} |
| `unrecognizedNodeProcesses` | {'int': 3829} |
| `unrecognizedNodePssKb` | {'int': 3829} |
| `webBotAuthPssKb` | {'int': 3829} |
| `windowRouterPssKb` | {'int': 3829} |
| `xfcePanelPssKb` | {'int': 3829} |
| `xvfbPssKb` | {'int': 3829} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 889} |
| `kind` | {'str': 889} |
| `source` | {'str': 889} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3829 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

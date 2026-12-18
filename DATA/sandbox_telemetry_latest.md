# sandbox_telemetry_parse — 2026-12-19 00:42:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6298036 lines=13669
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6143 |
| `process_role_sample` | 6143 |
| `store_fuse_start` | 1373 |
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
| `chromeBrowserPssKb` | {'int': 6143} |
| `chromeGpuPssKb` | {'int': 6143} |
| `chromeOtherPssKb` | {'int': 6143} |
| `chromeProcesses` | {'int': 6143} |
| `chromeProfiles` | {'int': 6143} |
| `chromeRendererMaxPssKb` | {'int': 6143} |
| `chromeRendererPssKb` | {'int': 6143} |
| `chromeRenderers` | {'int': 6143} |
| `chromeTabs` | {'int': 6143} |
| `chromeTabsProbedProfiles` | {'int': 6143} |
| `chromeUtilityPssKb` | {'int': 6143} |
| `desktopPssKb` | {'int': 6143} |
| `hostPssKb` | {'int': 6143} |
| `kind` | {'str': 6143} |
| `memAvailableKb` | {'int': 6143} |
| `memTotalKb` | {'int': 6143} |
| `otherPssKb` | {'int': 6143} |
| `processes` | {'int': 6143} |
| `pssFallbackProcesses` | {'int': 6143} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6143} |
| `boundedLogPssKb` | {'int': 6143} |
| `boxNodeOtherPssKb` | {'int': 6143} |
| `cookiePersistPssKb` | {'int': 6143} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6143} |
| `execDaemonWindowProcesses` | {'int': 6143} |
| `execDaemonWindowPssKb` | {'int': 6143} |
| `kind` | {'str': 6143} |
| `playwrightServerPssKb` | {'int': 6143} |
| `playwrightWorkerPssKb` | {'int': 6143} |
| `sandHostPssKb` | {'int': 6143} |
| `sessionSyncPssKb` | {'int': 6143} |
| `supervisorPssKb` | {'int': 6143} |
| `uaGovernorPssKb` | {'int': 6143} |
| `unrecognizedNodeProcesses` | {'int': 6143} |
| `unrecognizedNodePssKb` | {'int': 6143} |
| `webBotAuthPssKb` | {'int': 6143} |
| `windowRouterPssKb` | {'int': 6143} |
| `xfcePanelPssKb` | {'int': 6143} |
| `xvfbPssKb` | {'int': 6143} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1373} |
| `kind` | {'str': 1373} |
| `source` | {'str': 1373} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6143 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

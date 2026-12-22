# sandbox_telemetry_parse — 2026-12-22 16:44:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7727256 lines=16762
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7539 |
| `process_role_sample` | 7539 |
| `store_fuse_start` | 1672 |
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
| `chromeBrowserPssKb` | {'int': 7539} |
| `chromeGpuPssKb` | {'int': 7539} |
| `chromeOtherPssKb` | {'int': 7539} |
| `chromeProcesses` | {'int': 7539} |
| `chromeProfiles` | {'int': 7539} |
| `chromeRendererMaxPssKb` | {'int': 7539} |
| `chromeRendererPssKb` | {'int': 7539} |
| `chromeRenderers` | {'int': 7539} |
| `chromeTabs` | {'int': 7539} |
| `chromeTabsProbedProfiles` | {'int': 7539} |
| `chromeUtilityPssKb` | {'int': 7539} |
| `desktopPssKb` | {'int': 7539} |
| `hostPssKb` | {'int': 7539} |
| `kind` | {'str': 7539} |
| `memAvailableKb` | {'int': 7539} |
| `memTotalKb` | {'int': 7539} |
| `otherPssKb` | {'int': 7539} |
| `processes` | {'int': 7539} |
| `pssFallbackProcesses` | {'int': 7539} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7539} |
| `boundedLogPssKb` | {'int': 7539} |
| `boxNodeOtherPssKb` | {'int': 7539} |
| `cookiePersistPssKb` | {'int': 7539} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7539} |
| `execDaemonWindowProcesses` | {'int': 7539} |
| `execDaemonWindowPssKb` | {'int': 7539} |
| `kind` | {'str': 7539} |
| `playwrightServerPssKb` | {'int': 7539} |
| `playwrightWorkerPssKb` | {'int': 7539} |
| `sandHostPssKb` | {'int': 7539} |
| `sessionSyncPssKb` | {'int': 7539} |
| `supervisorPssKb` | {'int': 7539} |
| `uaGovernorPssKb` | {'int': 7539} |
| `unrecognizedNodeProcesses` | {'int': 7539} |
| `unrecognizedNodePssKb` | {'int': 7539} |
| `webBotAuthPssKb` | {'int': 7539} |
| `windowRouterPssKb` | {'int': 7539} |
| `xfcePanelPssKb` | {'int': 7539} |
| `xvfbPssKb` | {'int': 7539} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1672} |
| `kind` | {'str': 1672} |
| `source` | {'str': 1672} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7539 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

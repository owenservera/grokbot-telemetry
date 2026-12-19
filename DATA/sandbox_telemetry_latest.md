# sandbox_telemetry_parse — 2026-12-19 06:23:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6548110 lines=14208
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6388 |
| `process_role_sample` | 6388 |
| `store_fuse_start` | 1422 |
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
| `chromeBrowserPssKb` | {'int': 6388} |
| `chromeGpuPssKb` | {'int': 6388} |
| `chromeOtherPssKb` | {'int': 6388} |
| `chromeProcesses` | {'int': 6388} |
| `chromeProfiles` | {'int': 6388} |
| `chromeRendererMaxPssKb` | {'int': 6388} |
| `chromeRendererPssKb` | {'int': 6388} |
| `chromeRenderers` | {'int': 6388} |
| `chromeTabs` | {'int': 6388} |
| `chromeTabsProbedProfiles` | {'int': 6388} |
| `chromeUtilityPssKb` | {'int': 6388} |
| `desktopPssKb` | {'int': 6388} |
| `hostPssKb` | {'int': 6388} |
| `kind` | {'str': 6388} |
| `memAvailableKb` | {'int': 6388} |
| `memTotalKb` | {'int': 6388} |
| `otherPssKb` | {'int': 6388} |
| `processes` | {'int': 6388} |
| `pssFallbackProcesses` | {'int': 6388} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6388} |
| `boundedLogPssKb` | {'int': 6388} |
| `boxNodeOtherPssKb` | {'int': 6388} |
| `cookiePersistPssKb` | {'int': 6388} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6388} |
| `execDaemonWindowProcesses` | {'int': 6388} |
| `execDaemonWindowPssKb` | {'int': 6388} |
| `kind` | {'str': 6388} |
| `playwrightServerPssKb` | {'int': 6388} |
| `playwrightWorkerPssKb` | {'int': 6388} |
| `sandHostPssKb` | {'int': 6388} |
| `sessionSyncPssKb` | {'int': 6388} |
| `supervisorPssKb` | {'int': 6388} |
| `uaGovernorPssKb` | {'int': 6388} |
| `unrecognizedNodeProcesses` | {'int': 6388} |
| `unrecognizedNodePssKb` | {'int': 6388} |
| `webBotAuthPssKb` | {'int': 6388} |
| `windowRouterPssKb` | {'int': 6388} |
| `xfcePanelPssKb` | {'int': 6388} |
| `xvfbPssKb` | {'int': 6388} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1422} |
| `kind` | {'str': 1422} |
| `source` | {'str': 1422} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6388 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

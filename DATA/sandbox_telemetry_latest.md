# sandbox_telemetry_parse — 2026-12-17 07:26:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4500694 lines=9787
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4388 |
| `process_role_sample` | 4388 |
| `store_fuse_start` | 1001 |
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
| `chromeBrowserPssKb` | {'int': 4388} |
| `chromeGpuPssKb` | {'int': 4388} |
| `chromeOtherPssKb` | {'int': 4388} |
| `chromeProcesses` | {'int': 4388} |
| `chromeProfiles` | {'int': 4388} |
| `chromeRendererMaxPssKb` | {'int': 4388} |
| `chromeRendererPssKb` | {'int': 4388} |
| `chromeRenderers` | {'int': 4388} |
| `chromeTabs` | {'int': 4388} |
| `chromeTabsProbedProfiles` | {'int': 4388} |
| `chromeUtilityPssKb` | {'int': 4388} |
| `desktopPssKb` | {'int': 4388} |
| `hostPssKb` | {'int': 4388} |
| `kind` | {'str': 4388} |
| `memAvailableKb` | {'int': 4388} |
| `memTotalKb` | {'int': 4388} |
| `otherPssKb` | {'int': 4388} |
| `processes` | {'int': 4388} |
| `pssFallbackProcesses` | {'int': 4388} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4388} |
| `boundedLogPssKb` | {'int': 4388} |
| `boxNodeOtherPssKb` | {'int': 4388} |
| `cookiePersistPssKb` | {'int': 4388} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4388} |
| `execDaemonWindowProcesses` | {'int': 4388} |
| `execDaemonWindowPssKb` | {'int': 4388} |
| `kind` | {'str': 4388} |
| `playwrightServerPssKb` | {'int': 4388} |
| `playwrightWorkerPssKb` | {'int': 4388} |
| `sandHostPssKb` | {'int': 4388} |
| `sessionSyncPssKb` | {'int': 4388} |
| `supervisorPssKb` | {'int': 4388} |
| `uaGovernorPssKb` | {'int': 4388} |
| `unrecognizedNodeProcesses` | {'int': 4388} |
| `unrecognizedNodePssKb` | {'int': 4388} |
| `webBotAuthPssKb` | {'int': 4388} |
| `windowRouterPssKb` | {'int': 4388} |
| `xfcePanelPssKb` | {'int': 4388} |
| `xvfbPssKb` | {'int': 4388} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1001} |
| `kind` | {'str': 1001} |
| `source` | {'str': 1001} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4388 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-17 22:57:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5203851 lines=11299
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5073 |
| `process_role_sample` | 5073 |
| `store_fuse_start` | 1143 |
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
| `chromeBrowserPssKb` | {'int': 5073} |
| `chromeGpuPssKb` | {'int': 5073} |
| `chromeOtherPssKb` | {'int': 5073} |
| `chromeProcesses` | {'int': 5073} |
| `chromeProfiles` | {'int': 5073} |
| `chromeRendererMaxPssKb` | {'int': 5073} |
| `chromeRendererPssKb` | {'int': 5073} |
| `chromeRenderers` | {'int': 5073} |
| `chromeTabs` | {'int': 5073} |
| `chromeTabsProbedProfiles` | {'int': 5073} |
| `chromeUtilityPssKb` | {'int': 5073} |
| `desktopPssKb` | {'int': 5073} |
| `hostPssKb` | {'int': 5073} |
| `kind` | {'str': 5073} |
| `memAvailableKb` | {'int': 5073} |
| `memTotalKb` | {'int': 5073} |
| `otherPssKb` | {'int': 5073} |
| `processes` | {'int': 5073} |
| `pssFallbackProcesses` | {'int': 5073} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5073} |
| `boundedLogPssKb` | {'int': 5073} |
| `boxNodeOtherPssKb` | {'int': 5073} |
| `cookiePersistPssKb` | {'int': 5073} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5073} |
| `execDaemonWindowProcesses` | {'int': 5073} |
| `execDaemonWindowPssKb` | {'int': 5073} |
| `kind` | {'str': 5073} |
| `playwrightServerPssKb` | {'int': 5073} |
| `playwrightWorkerPssKb` | {'int': 5073} |
| `sandHostPssKb` | {'int': 5073} |
| `sessionSyncPssKb` | {'int': 5073} |
| `supervisorPssKb` | {'int': 5073} |
| `uaGovernorPssKb` | {'int': 5073} |
| `unrecognizedNodeProcesses` | {'int': 5073} |
| `unrecognizedNodePssKb` | {'int': 5073} |
| `webBotAuthPssKb` | {'int': 5073} |
| `windowRouterPssKb` | {'int': 5073} |
| `xfcePanelPssKb` | {'int': 5073} |
| `xvfbPssKb` | {'int': 5073} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1143} |
| `kind` | {'str': 1143} |
| `source` | {'str': 1143} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5073 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

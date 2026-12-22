# sandbox_telemetry_parse — 2026-12-22 08:03:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7381444 lines=16009
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7203 |
| `process_role_sample` | 7203 |
| `store_fuse_start` | 1591 |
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
| `chromeBrowserPssKb` | {'int': 7203} |
| `chromeGpuPssKb` | {'int': 7203} |
| `chromeOtherPssKb` | {'int': 7203} |
| `chromeProcesses` | {'int': 7203} |
| `chromeProfiles` | {'int': 7203} |
| `chromeRendererMaxPssKb` | {'int': 7203} |
| `chromeRendererPssKb` | {'int': 7203} |
| `chromeRenderers` | {'int': 7203} |
| `chromeTabs` | {'int': 7203} |
| `chromeTabsProbedProfiles` | {'int': 7203} |
| `chromeUtilityPssKb` | {'int': 7203} |
| `desktopPssKb` | {'int': 7203} |
| `hostPssKb` | {'int': 7203} |
| `kind` | {'str': 7203} |
| `memAvailableKb` | {'int': 7203} |
| `memTotalKb` | {'int': 7203} |
| `otherPssKb` | {'int': 7203} |
| `processes` | {'int': 7203} |
| `pssFallbackProcesses` | {'int': 7203} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7203} |
| `boundedLogPssKb` | {'int': 7203} |
| `boxNodeOtherPssKb` | {'int': 7203} |
| `cookiePersistPssKb` | {'int': 7203} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7203} |
| `execDaemonWindowProcesses` | {'int': 7203} |
| `execDaemonWindowPssKb` | {'int': 7203} |
| `kind` | {'str': 7203} |
| `playwrightServerPssKb` | {'int': 7203} |
| `playwrightWorkerPssKb` | {'int': 7203} |
| `sandHostPssKb` | {'int': 7203} |
| `sessionSyncPssKb` | {'int': 7203} |
| `supervisorPssKb` | {'int': 7203} |
| `uaGovernorPssKb` | {'int': 7203} |
| `unrecognizedNodeProcesses` | {'int': 7203} |
| `unrecognizedNodePssKb` | {'int': 7203} |
| `webBotAuthPssKb` | {'int': 7203} |
| `windowRouterPssKb` | {'int': 7203} |
| `xfcePanelPssKb` | {'int': 7203} |
| `xvfbPssKb` | {'int': 7203} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1591} |
| `kind` | {'str': 1591} |
| `source` | {'str': 1591} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7203 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-22 09:24:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7439114 lines=16135
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7259 |
| `process_role_sample` | 7259 |
| `store_fuse_start` | 1605 |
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
| `chromeBrowserPssKb` | {'int': 7259} |
| `chromeGpuPssKb` | {'int': 7259} |
| `chromeOtherPssKb` | {'int': 7259} |
| `chromeProcesses` | {'int': 7259} |
| `chromeProfiles` | {'int': 7259} |
| `chromeRendererMaxPssKb` | {'int': 7259} |
| `chromeRendererPssKb` | {'int': 7259} |
| `chromeRenderers` | {'int': 7259} |
| `chromeTabs` | {'int': 7259} |
| `chromeTabsProbedProfiles` | {'int': 7259} |
| `chromeUtilityPssKb` | {'int': 7259} |
| `desktopPssKb` | {'int': 7259} |
| `hostPssKb` | {'int': 7259} |
| `kind` | {'str': 7259} |
| `memAvailableKb` | {'int': 7259} |
| `memTotalKb` | {'int': 7259} |
| `otherPssKb` | {'int': 7259} |
| `processes` | {'int': 7259} |
| `pssFallbackProcesses` | {'int': 7259} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7259} |
| `boundedLogPssKb` | {'int': 7259} |
| `boxNodeOtherPssKb` | {'int': 7259} |
| `cookiePersistPssKb` | {'int': 7259} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7259} |
| `execDaemonWindowProcesses` | {'int': 7259} |
| `execDaemonWindowPssKb` | {'int': 7259} |
| `kind` | {'str': 7259} |
| `playwrightServerPssKb` | {'int': 7259} |
| `playwrightWorkerPssKb` | {'int': 7259} |
| `sandHostPssKb` | {'int': 7259} |
| `sessionSyncPssKb` | {'int': 7259} |
| `supervisorPssKb` | {'int': 7259} |
| `uaGovernorPssKb` | {'int': 7259} |
| `unrecognizedNodeProcesses` | {'int': 7259} |
| `unrecognizedNodePssKb` | {'int': 7259} |
| `webBotAuthPssKb` | {'int': 7259} |
| `windowRouterPssKb` | {'int': 7259} |
| `xfcePanelPssKb` | {'int': 7259} |
| `xvfbPssKb` | {'int': 7259} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1605} |
| `kind` | {'str': 1605} |
| `source` | {'str': 1605} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7259 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

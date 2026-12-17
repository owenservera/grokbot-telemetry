# sandbox_telemetry_parse — 2026-12-17 09:28:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4600985 lines=9999
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4486 |
| `process_role_sample` | 4486 |
| `store_fuse_start` | 1017 |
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
| `chromeBrowserPssKb` | {'int': 4486} |
| `chromeGpuPssKb` | {'int': 4486} |
| `chromeOtherPssKb` | {'int': 4486} |
| `chromeProcesses` | {'int': 4486} |
| `chromeProfiles` | {'int': 4486} |
| `chromeRendererMaxPssKb` | {'int': 4486} |
| `chromeRendererPssKb` | {'int': 4486} |
| `chromeRenderers` | {'int': 4486} |
| `chromeTabs` | {'int': 4486} |
| `chromeTabsProbedProfiles` | {'int': 4486} |
| `chromeUtilityPssKb` | {'int': 4486} |
| `desktopPssKb` | {'int': 4486} |
| `hostPssKb` | {'int': 4486} |
| `kind` | {'str': 4486} |
| `memAvailableKb` | {'int': 4486} |
| `memTotalKb` | {'int': 4486} |
| `otherPssKb` | {'int': 4486} |
| `processes` | {'int': 4486} |
| `pssFallbackProcesses` | {'int': 4486} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4486} |
| `boundedLogPssKb` | {'int': 4486} |
| `boxNodeOtherPssKb` | {'int': 4486} |
| `cookiePersistPssKb` | {'int': 4486} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4486} |
| `execDaemonWindowProcesses` | {'int': 4486} |
| `execDaemonWindowPssKb` | {'int': 4486} |
| `kind` | {'str': 4486} |
| `playwrightServerPssKb` | {'int': 4486} |
| `playwrightWorkerPssKb` | {'int': 4486} |
| `sandHostPssKb` | {'int': 4486} |
| `sessionSyncPssKb` | {'int': 4486} |
| `supervisorPssKb` | {'int': 4486} |
| `uaGovernorPssKb` | {'int': 4486} |
| `unrecognizedNodeProcesses` | {'int': 4486} |
| `unrecognizedNodePssKb` | {'int': 4486} |
| `webBotAuthPssKb` | {'int': 4486} |
| `windowRouterPssKb` | {'int': 4486} |
| `xfcePanelPssKb` | {'int': 4486} |
| `xvfbPssKb` | {'int': 4486} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1017} |
| `kind` | {'str': 1017} |
| `source` | {'str': 1017} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4486 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

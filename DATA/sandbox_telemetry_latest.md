# sandbox_telemetry_parse — 2026-12-18 05:51:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5512143 lines=11956
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5375 |
| `process_role_sample` | 5375 |
| `store_fuse_start` | 1196 |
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
| `chromeBrowserPssKb` | {'int': 5375} |
| `chromeGpuPssKb` | {'int': 5375} |
| `chromeOtherPssKb` | {'int': 5375} |
| `chromeProcesses` | {'int': 5375} |
| `chromeProfiles` | {'int': 5375} |
| `chromeRendererMaxPssKb` | {'int': 5375} |
| `chromeRendererPssKb` | {'int': 5375} |
| `chromeRenderers` | {'int': 5375} |
| `chromeTabs` | {'int': 5375} |
| `chromeTabsProbedProfiles` | {'int': 5375} |
| `chromeUtilityPssKb` | {'int': 5375} |
| `desktopPssKb` | {'int': 5375} |
| `hostPssKb` | {'int': 5375} |
| `kind` | {'str': 5375} |
| `memAvailableKb` | {'int': 5375} |
| `memTotalKb` | {'int': 5375} |
| `otherPssKb` | {'int': 5375} |
| `processes` | {'int': 5375} |
| `pssFallbackProcesses` | {'int': 5375} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5375} |
| `boundedLogPssKb` | {'int': 5375} |
| `boxNodeOtherPssKb` | {'int': 5375} |
| `cookiePersistPssKb` | {'int': 5375} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5375} |
| `execDaemonWindowProcesses` | {'int': 5375} |
| `execDaemonWindowPssKb` | {'int': 5375} |
| `kind` | {'str': 5375} |
| `playwrightServerPssKb` | {'int': 5375} |
| `playwrightWorkerPssKb` | {'int': 5375} |
| `sandHostPssKb` | {'int': 5375} |
| `sessionSyncPssKb` | {'int': 5375} |
| `supervisorPssKb` | {'int': 5375} |
| `uaGovernorPssKb` | {'int': 5375} |
| `unrecognizedNodeProcesses` | {'int': 5375} |
| `unrecognizedNodePssKb` | {'int': 5375} |
| `webBotAuthPssKb` | {'int': 5375} |
| `windowRouterPssKb` | {'int': 5375} |
| `xfcePanelPssKb` | {'int': 5375} |
| `xvfbPssKb` | {'int': 5375} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1196} |
| `kind` | {'str': 1196} |
| `source` | {'str': 1196} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5375 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
